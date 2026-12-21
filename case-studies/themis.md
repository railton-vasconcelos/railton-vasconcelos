# Case Study — THEMIS

> **Status:** Repositório privado (sistema institucional — ATLab/UFC) · *Walkthrough técnico disponível sob solicitação.*

## Problema

Em laboratórios de pesquisa com dezenas de projetos e equipamentos compartilhados, o controle de empréstimos, cautelas e termos de responsabilidade costuma depender de documentos editados manualmente, e-mails soltos e dificuldade de rastrear histórico e assinaturas.

O **THEMIS** digitaliza esse fluxo ponta a ponta: cadastro de projetos, equipamentos e pessoas, geração automática de termos a partir de templates `.docx` e captura de assinatura com trilha de auditoria.

## Arquitetura

```mermaid
flowchart LR
    U["Pesquisador / Gestor"] -->|OIDC + PKCE| FE["Frontend (TypeScript)"]
    FE -->|REST API| BE["Backend (Python)"]
    BE --> DB[("Banco Relacional + Alembic")]
    BE --> T["Templates .docx -> PDF"]
    BE --> ST["Storage Local / Protegido"]
    BE -->|SSO| ID["Authentik (OIDC)"]
    BE -->|Notificações| SMTP["SMTP TLS"]
```

## Stack Principal

- **Backend:** Python, Alembic (migrações), SQLAlchemy, autenticação OIDC com PKCE, rate limiting
- **Documentos & Assinatura:** geração dinâmica a partir de templates `.docx`, conversão para PDF e trilha de assinatura eletrônica
- **Frontend:** TypeScript, interface web responsiva
- **Infraestrutura:** Docker, CI/CD com GitHub Actions, proxy reverso confiável e storage isolado

## Decisões Técnicas de Destaque

1. **Hardening de upload de templates `.docx`:** limites explícitos contra *zip bomb* (`MAX_DOCX_UNCOMPRESSED_MB`, `MAX_ZIP_ENTRIES` e `MAX_UPLOAD_MB`) antes de qualquer processamento.
2. **Autenticação institucional com PKCE:** integração OIDC desacoplada com sessões expirando por inatividade e tempo absoluto (`SESSION_TTL_MINUTES` / `SESSION_ABSOLUTE_HOURS`).
3. **Tokens de assinatura com TTL curto e rate limit:** endpoints públicos de leitura/assinatura têm controle de taxa independente para evitar abuso.
4. **Rastreabilidade completa:** logs de auditoria para emissão de termos, empréstimos e alterações de inventário.

---

[← Voltar ao perfil](../README.md)

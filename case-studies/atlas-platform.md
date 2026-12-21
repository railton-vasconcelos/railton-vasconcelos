# Case Study — ATLAS Platform

> **Status:** Repositório privado (infraestrutura em produção) · *Walkthrough técnico e demo ao vivo disponíveis sob solicitação.*

## Problema

Equipes de infraestrutura self-hosted e laboratórios de P&D geralmente operam com ferramentas desconectadas: inventário de máquinas em planilhas, gestão manual de IPs, acesso SSH sem trilha de auditoria e deploy fragmentado entre múltiplos hosts Proxmox.

O **ATLAS Platform** foi projetado para centralizar a operação de infraestrutura em uma única plataforma web com SSO, auditoria e automação segura.

## Arquitetura

```mermaid
flowchart LR
    U["Operador / Admin"] -->|OIDC / SSO| F["Frontend (React + TS + xterm.js)"]
    F -->|REST + WebSocket| B["Backend (Go / Fiber)"]
    AI["Agente / Automação"] -->|MCP Server| B
    B --> PG[("PostgreSQL (pgcrypto)")]
    B --> R[("Redis")]
    B -->|SSH Auditado| N["Servidores Linux"]
    B -->|API| P["Cluster Proxmox VE"]
    B -->|Identity| ID["Authentik (OIDC)"]
```

## Stack Principal

- **Backend:** Go (Fiber), PostgreSQL (`pgcrypto` para credenciais em repouso), Redis, WebSockets
- **Frontend:** React, TypeScript, Tailwind CSS, `xterm.js` (terminal SSH web)
- **Identidade & Segurança:** OIDC / SSO (Authentik), RBAC, criptografia de credenciais desacoplada por chave de vault, validação estrita de domínios/e-mails, `.gitleaks.toml`
- **Automação & IA:** Servidor MCP (Model Context Protocol) integrado à API para diagnóstico e consulta segura
- **CI/CD & Operação:** GitHub Actions com pipeline Blue/Green zero-downtime e promoção por digest imutável (`@sha256:...`)

## Decisões Técnicas de Destaque

1. **Separação de segredos (`pgcrypto` + vault key):** credenciais gerenciadas pela plataforma são armazenadas criptografadas com chave desacoplada do banco.
2. **Deploy Blue/Green por digest imutável:** a imagem validada em staging é promovida para produção exatamente pelo mesmo digest `@sha256`, eliminando divergência entre *build* e *runtime*.
3. **Auditoria por padrão:** sessões SSH e ações administrativas ficam registradas com trilha de auditoria e controle de acesso baseado em papéis.
4. **Hardening contínuo:** varredura de segredos no repositório, testes automatizados de validação de entrada e rollback rápido.

---

[← Voltar ao perfil](../README.md)

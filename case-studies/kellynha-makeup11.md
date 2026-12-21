# Case Study — Kellynha Makeup 11

> **Status:** Repositório privado (aplicativo comercial em produção) · *Walkthrough técnico disponível sob solicitação.*

## Problema

Pequenos negócios de varejo (maquiagens, roupas e acessórios) geralmente perdem controle de estoque, pedidos em aberto e fluxo de caixa quando operam apenas em cadernos ou planilhas no celular.

O **Kellynha Makeup 11** é um aplicativo Android feito sob medida para gerir clientes, pedidos, estoque e financeiro com sincronização em nuvem e atualizações OTA sem depender da Play Store.

## Arquitetura

```mermaid
flowchart LR
    APP["App Android (React + TS + Capacitor)"] --> FB["Firebase / Firestore"]
    CI["GitHub Actions (CI)"] -->|Build web bundle| OTA["Repo Público OTA (versao.json + zip)"]
    APP -->|Check de versão| OTA
```

## Stack Principal

- **Mobile / Frontend:** React, TypeScript, Capacitor (Android)
- **Backend / Dados:** Firebase / Firestore
- **Distribuição & CI/CD:** GitHub Actions com pipeline automatizado de build, emulador e publicação de pacotes OTA

## Decisões Técnicas de Destaque

1. **Atualizações OTA desacopladas:** o código-fonte fica privado enquanto apenas os pacotes web compilados (`versao.json` e `.zip`) são publicados em um repositório de artefatos dedicado.
2. **Fluxo comercial enxuto:** foco em operação rápida no celular (pedidos, baixa de estoque e resumo de caixa em poucos toques).
3. **Entrega contínua automatizada:** workflows separados para CI, validação em emulador e publicação de versão.

---

[← Voltar ao perfil](../README.md)

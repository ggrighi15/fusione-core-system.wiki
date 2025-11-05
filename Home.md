# Fusione Core System — Wiki

Bem-vindo à base de conhecimento do **Fusione Core System**.

> **Objetivo:** documentar arquitetura, padrões, guias de operação e rotas para dev/ops/jurídico.

---

## 🔎 Índice rápido
- [Visão geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Ambiente de desenvolvimento](#ambiente-de-desenvolvimento)
- [Executar local](#executar-local)
- [Padrões (branches, commits, versionamento)](#padrões-branches-commits-versionamento)
- [CI/CD](#cicd)
- [Segurança & Segredos](#segurança--segredos)
- [Observabilidade](#observabilidade)
- [Painéis & Dados](#painéis--dados)
- [Checklist de PR](#checklist-de-pr)
- [Roadmap](#roadmap)
- [FAQ](#faq)

---

## Visão geral
- **Stack:** .NET 8 API • Angular 17 • Python ETL • Docker Compose • Redis • SQL Server / Postgres / MariaDB.
- **Módulos:** Contingências, Contratos, Procurações, Integrações (PJe, DataJud, etc.).
- **Princípios:** automação first, logs rastreáveis, zero “config manual”.

## Arquitetura
- Mensageria/Cache: Redis  
- Armazenamento de arquivos: MinIO/OneDrive/Drive (conforme módulo)

## Ambiente de desenvolvimento
1. Instale: Docker Desktop, .NET 8 SDK, Node 20+, Python 3.11+.
2. Clone o repo principal e o **wiki** (ver abaixo “Editar pelo git”).
3. `cp .env.example .env` e preencha apenas o essencial (strings locais).

## Executar local
```bash
# backend
dotnet restore && dotnet build
dotnet run --project src/Api

# frontend
cd web && npm i && npm start

# stack completa
docker compose up -d==

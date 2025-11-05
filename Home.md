# FusioneCore

Monorepo para o ecossistema FusioneCore, reunindo frontend Angular, gateway de API em Node.js (Express/Nest) e bots utilitários. Este README foi feito para o GitHub, com foco em instalação rápida, execução local e referências de documentação.

- Raiz recomendada do workspace: `C:\FusioneCore`
- Módulos principais:
  - `webapp` — Frontend Angular
  - `services/api-gateway` — Backend Node.js (Express por padrão, Nest opcional)
  - `bots/runner` — Ferramentas/bots em Node.js
- Orquestração: `docker-compose.yml`
- Variáveis: modelos em `.env.example` (quando disponíveis) e segredos via Vault

## Sumário
- [Visão Geral](#visão-geral)
- [Pré-requisitos](#pré-requisitos)
- [Execução Rápida](#execução-rápida)
- [Desenvolvimento Local](#desenvolvimento-local)
- [Testes](#testes)
- [Docker Compose](#docker-compose)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Documentação](#documentação)
- [Contribuição](#contribuição)
- [Roadmap](#roadmap)

## Visão Geral
O FusioneCore integra um frontend Angular com um gateway de API em Node.js e serviços auxiliares. O backend pode operar em dois modos:

- `Express` (default): Start simples usando `server.js`.
- `NestJS` (opcional): Start com `nest start` em modo watch.

Convenientes scripts PowerShell padronizam o start local para Windows.

## Pré-requisitos
- `Node.js` LTS (18+ recomendado)
- `npm` 9+
- `Angular CLI` (para `webapp`): `npm i -g @angular/cli`
- `Docker` e `Docker Compose` (para stack completa)
- `PowerShell` 5+ (para scripts em `scripts/*.ps1`)

## Execução Rápida
Use os scripts na pasta `scripts` para iniciar ambientes rapidamente.

- Backend (Express default):
  - `powershell -ExecutionPolicy Bypass -File scripts\start-backend.ps1`
  - Alternativa Nest: `powershell -ExecutionPolicy Bypass -File scripts\start-backend.ps1 -Mode nest`
- Frontend (Angular):
  - `powershell -ExecutionPolicy Bypass -File scripts\start-frontend.ps1`
- Stack completa (Docker Compose):
  - `powershell -ExecutionPolicy Bypass -File scripts\start-stack.ps1`

Observação: os scripts instalam dependências quando necessário e localizam os diretórios dinamicamente a partir da raiz.

## Desenvolvimento Local
Se preferir rodar manualmente:

- Backend — Express (padrão):
  - `cd services/api-gateway`
  - `npm ci` (ou `npm install`)
  - `npm start` (executa `node server.js`)
- Backend — Nest (opcional):
  - `cd services/api-gateway`
  - `npm ci`
  - `npm run start:nest`
- Frontend — Angular:
  - `cd webapp`
  - `npm ci`
  - `npm run start` (Angular dev server em `http://localhost:4200/`)
- Bots Runner:
  - `cd bots/runner`
  - `npm ci`
  - `node index.js` (ver utilitários disponíveis) ou `npm test`

## Testes
- Webapp (Karma/Jasmine):
  - `cd webapp`
  - `npm test`
- API Gateway (Jest):
  - `cd services/api-gateway`
  - `npm test`
  - Integração CNJ: defina `CNJ_TEST_PROCESS_NUMBER` para habilitar testes de integração.
    - PowerShell: ``$env:CNJ_TEST_PROCESS_NUMBER = "0000000-00.0000.0.00.0000"``
- Bots Runner (Jest):
  - `cd bots/runner`
  - `npm test`

## Docker Compose
- Subir stack completa:
  - `docker compose up -d`
- Logs:
  - `docker compose logs -f`
- Descer stack:
  - `docker compose down`

Arquivo: `docker-compose.yml` na raiz.

## Estrutura do Projeto
Principais diretórios:

```
FusioneCore/
├── webapp/                 # Angular frontend
├── services/
│   └── api-gateway/        # Node.js backend (Express/Nest)
├── bots/
│   └── runner/             # Bots utilitários (Node.js)
├── scripts/                # Scripts de conveniência PowerShell/Node
├── docs/                   # Documentação técnica e operacional
└── docker-compose.yml      # Orquestração de contêineres
```

## Documentação
- Índice navegável: `docs/DOCS-INDEX.md`
- Guia rápido de dev: `docs/DEV-QUICKSTART.md`
- Mapeamento de módulos: `docs/MODULOS-SISTEMA.md`
- Operações/Deploy: `docs/OPERATIONS.md`, `docs/DEPLOYMENT.md`
- Portas e serviços: `docs/PORTS.md`

## Contribuição
- Padrões de branches, commits e tags: ver `docs/CONTRIBUTING.md`
- PR Checklist, segurança e observabilidade: ver `docs/technical/CHECKLISTS.md`, `docs/TECHNICAL_DOCUMENTATION.md`

## Roadmap
- Roadmap técnico e histórico de progresso: `docs/technical/ROADMAP.md`, `docs/technical/progress.md`
- Resumo do projeto: `docs/PROJECT_SUMMARY.md`

---

Sugestões:
- Padronizar nomes de arquivos (minúsculas, hífen, sem espaços) para melhor compatibilidade.
- Consolidar documentos duplicados e manter links relativos dentro de `docs/`.


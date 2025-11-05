# Fusione Core System — Wiki

Bem-vindo à base de conhecimento do **Fusione Core System**.

> **Objetivo:** documentar arquitetura, padrões, guias de operação e rotas para dev/ops/jurídico.

---

## 🔎 Índice rápido
- [Visão geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Ambiente de desenvolvimento](#ambiente-de-desenvolvimento)
- [Executar local](#executar-local)
- [Módulos do Sistema](#módulos-do-sistema)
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
- **Stack:** .NET **9** API • Angular 17 • Python (ETL/Streamlit) • Docker Compose • Redis • **Postgres** (primário).
- **Domínios:** Contencioso, Consultivo, Contratos, Instituições, Pessoas/Procurações, Requisições, Financeiro, Imobiliária, Integração ERP, Time-sheet, Análises Gerenciais e Preditivas (Parker).
- **Princípios:** automação first, logs rastreáveis, zero “config manual”.

## Arquitetura
[Front-End (Angular 17)]
↓
[API .NET 9] → [Workers/Hangfire]
↓
[Postgres] [Redis]
↓
[ETL/Streamlit → Painéis]
↘ [MinIO/OneDrive/Drive]

markdown
Copiar código
- **Mensageria/Cache:** Redis  
- **Arquivos:** MinIO/OneDrive/Drive (por módulo)

## Ambiente de desenvolvimento
1. Instale: **Docker Desktop**, **.NET 9 SDK**, **Node 20+**, **Python 3.11+**.
2. Clone o repo principal e a **wiki** (via `fusione-core-system.wiki.git`) para editar local.
3. Copie variáveis: `cp .env.example .env` e preencha o mínimo (conexões locais).

## Executar local
```bash
# backend
dotnet restore && dotnet build
dotnet run --project src/Api

# frontend
cd web && npm i && npm start

# stack completa (DB/Redis/etc.)
docker compose up -d
Módulos do Sistema
Mapeamento rápido dos diretórios locais (OneDrive). Use como referência de documentação detalhada por página própria.

Módulo	Caminho
Requisições	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Módulo Requisições
Time-sheet	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Módulo Time-sheet
Parker — Análises Preditivas	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Parker - Análises Preditivas
Semicustomização	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Semicustomização
Start (bootstrap)	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\start
Tabelas Contencioso	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Tabelas Contencioso
Tabelas Genéricas	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Tabelas Genéricas
Administração do Sistema	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Administração do Sistema
Aplicativos	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Aplicativos
Atualização Monetária	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Atualização Monetária
Lista de permissões	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Lista de permissões
Lista de relatórios	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Lista de relatórios
Lista de tarefas	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Lista de tarefas
Análises Gerenciais	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Módulo Análises Gerenciais
Consultivo	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Módulo Consultivo
Contencioso	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Módulo Contencioso
Financeiro	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Módulo Financeiro
Imobiliária	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Módulo Imobiliária
Integração ERP	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\Módulo Integração ERP
README geral	C:\Users\Gustavo_ri\OneDrive\FusioneCore\Sistema\README.md

Relacionados: Pessoas, Procurações e Integrações (PJe, DataJud) ficam documentados nos módulos correspondentes.

Padrões (branches, commits, versionamento)
Branches: main (estável), develop (integração), feature/*, hotfix/*, release/*.

Commits (Conventional): feat: ..., fix: ..., docs: ..., chore: ....

Tags: vMAJOR.MINOR.PATCH (ex.: v1.4.2).

CI/CD
Build baseado em paths (API/Web/ETL/Docker).

Publicação de imagens no GHCR: ghcr.io/<owner>/<image>.

Gates: testes, lint e segurança antes de deploy.

Segurança & Segredos
Nada de segredos no git. Use GitHub Environments/Secrets.

Rotação trimestral e princípio do menor privilégio.

Observabilidade
Logs estruturados (JSON) + traceId.

Endpoints: /health e /ready.

Painéis & Dados
Painel de Contingências (Streamlit/Power BI).

Campos-chave: Pasta, Situação, Valor_Atualizado, Categoria, Risco, Polo.

Checklist de PR
 Compila e passa testes

 Lint/format OK

 Migrações de DB validadas

 Logs/erros cobertos

 Wiki atualizada (se aplicável)

Roadmap
 Integração DataJud + reconciliador

 Painel unificado com filtros por Situação/Categoria/Polo

 Robôs de extração (OCR) e classificação

FAQ
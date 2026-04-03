# Finance Agent — Project Context

## What this project does
Personal finance dashboard. Ingests credit card PDF statements,
extracts and categorizes transactions using a LangGraph agent
with a local Ollama LLM, stores to PostgreSQL, and serves a
FastAPI backend for Metabase + a React dashboard.

## Architecture
Ingestion:   PDF drop folder → watchdog → pdfplumber → raw rows
Agent:       LangGraph (parse → extract → categorize → dedup → write)
LLM:         Ollama local (llama3.1:8b for categorization, sqlcoder:7b for text-to-SQL)
Storage:     PostgreSQL (transactions, accounts, processed_files, category_overrides)
API:         FastAPI + asyncpg (async, API key auth, slowapi rate limiting)
Dashboard:   Metabase (points at Postgres directly) + React frontend (planned)
Infra:       Docker Compose — all services on finance-internal network

## Tech stack
Language:    Python 3.12
Agent:       LangGraph
API:         FastAPI + asyncpg + SQLAlchemy async
LLM client: openai SDK pointed at Ollama (base_url=http://ollama:11434/v1)
DB:          PostgreSQL 16 via asyncpg
PDF:         pdfplumber (primary), camelot (fallback for tables)
Containers: Docker Compose

## Project structure
finance-agent/
├── agent/              # LangGraph agent + nodes
│   ├── graph.py
│   └── nodes/          # parse, extract, categorize, dedup, write
├── app/                # FastAPI application
│   ├── main.py
│   ├── database.py
│   ├── schemas.py
│   ├── auth.py
│   └── routers/        # transactions, summary, categories, chat
├── ingestion/          # PDF watcher + parsers
│   ├── watcher.py
│   └── parsers/        # base.py + per-bank adapters
├── db/
│   └── migrations/     # Alembic migrations
├── scripts/
│   └── pull_models.sh
├── statements/         # PDF drop folder (gitignored)
├── docker-compose.yml
├── .env                # gitignored
└── CLAUDE.md           # this file

## Database schema
transactions    (id, account_id, date, merchant_raw, merchant_clean,
                 amount, currency, category, subcategory, tx_hash, created_at)
accounts        (id, bank_name, account_type, last4)
processed_files (id, filename, sha256, processed_at, tx_count)
category_overrides (merchant_raw, category, created_at)

## Security decisions
- Postgres has NO exposed ports — internal Docker network only
- API key auth via X-API-Key header (secrets.compare_digest)
- DB user finance_user has SELECT/INSERT/UPDATE only — no DROP/DELETE
- All ports bound to 127.0.0.1 — Tailscale handles remote access
- Ollama on internal network only — port 11434 not exposed

## Coding conventions
- Async everywhere (asyncpg, async def, AsyncSession)
- SQL via SQLAlchemy text() with named params — never f-string SQL
- Pydantic v2 for all schemas (model_config not class Config)
- One router file per domain (transactions, summary, categories, chat)
- Environment variables via os.getenv() — no hardcoded values
- Non-root Docker user: finance/finance

## What's built
[x] FastAPI skeleton (main.py, database.py, auth.py)
[x] Transactions router with filters
[x] Summary router (by-category, monthly, trends)
[x] Docker Compose with all services
[x] API key auth + rate limiting

## What's next
[ ] PDF parser base class + Chase adapter
[ ] LangGraph graph.py with node wiring
[ ] Categorizer node (Ollama llama3.1:8b)
[ ] Dedup checker (tx_hash fingerprint)
[ ] Alembic migrations for schema
[ ] /chat endpoint (text-to-SQL via sqlcoder:7b)
[ ] React dashboard components
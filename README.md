# Text-to-SQL Service

Ask questions about supply-chain data in plain English and get back the SQL **and** the results — safely.

A production-style AI service built with **FastAPI**, **PostgreSQL**, **SQLGlot** validation and a
**provider-agnostic LLM client** (local Ollama or a hosted OpenAI-compatible API such as Google Gemini).
It is tested, containerised, released through CI/CD and deployed on free-tier cloud services.

> All data in this project is **synthetic** (fictional suppliers, carriers and shipments).

## Live demo

| What | Link |
|---|---|
| Web app (Streamlit) | https://text2sql-frontend-t7pp.onrender.com/ |
| API health | https://text2sql-api-euan.onrender.com/health |
| API readiness | https://text2sql-api-euan.onrender.com/ready |

The API itself requires an `X-API-Key` header. Free-tier services sleep when idle, so the first
request can take about a minute.

![Web app answering a question](docs/screenshots/frontend.png)

---

## How it works

1. A user asks a question, e.g. *"How many shipments are delayed in each city?"*
2. The service builds a prompt with the database schema (tables, keys and sample values).
3. The LLM writes a SQL query.
4. **SQLGlot validates the query** before anything touches the database.
5. The query runs as a **read-only** database user with a time limit.
6. The API returns the SQL, the columns and the rows.

```mermaid
flowchart LR
    U["User"] --> F["Streamlit frontend"]
    F -->|"X-API-Key"| A["FastAPI service"]
    A --> G["SQL generator"]
    G --> L["LLM client: Ollama or Gemini"]
    G --> V["SQLGlot validator"]
    V -->|"safe SELECT only"| D[("PostgreSQL, read-only role")]
    D --> A
    A --> F
```

## Tech stack

| Area | Choice |
|---|---|
| API | FastAPI, Pydantic Settings, async httpx |
| LLM | Ollama `qwen2.5:3b` (local) or Gemini `gemini-3.5-flash-lite` (hosted, OpenAI-compatible API) |
| SQL safety | SQLGlot parsing and rule checks |
| Database | PostgreSQL 17 (local Docker), Neon managed Postgres (cloud), SQLAlchemy + psycopg |
| Frontend | Streamlit |
| Quality | pytest (43 tests), Ruff |
| Delivery | Docker, Docker Compose, GitHub Actions, GitHub Container Registry |
| Hosting | Render (free web services), Neon (free Postgres) |
| Observability | Structured JSON logs with request IDs and per-stage timings |

## Safety: defence in depth

The LLM is treated as untrusted. Several independent layers each stop dangerous SQL:

1. **Validator (SQLGlot):** exactly one statement, `SELECT` only, no `INSERT/UPDATE/DELETE/DROP/SELECT INTO`,
   blocked dangerous functions (e.g. `pg_*`, `dblink`, `set_config`), public schema only, and an allowlist of tables.
2. **Read-only database role:** `app_reader` has `SELECT` rights only and `default_transaction_read_only = on`.
3. **Statement timeout:** queries are cancelled after 5 seconds; connection limit of 10.
4. **Row limit:** results are capped (`MAX_ROWS`, default 200) and flagged as truncated.
5. **API key:** every query endpoint requires `X-API-Key`, compared in constant time.
6. **No secrets in code or images:** configuration comes from environment variables; `.env` is git-ignored and
   excluded from Docker images.

Verified on the cloud database: a `DELETE` is rejected ("cannot execute DELETE in a read-only transaction") and a
10-second query is cancelled by the statement timeout.

## Evaluation

The service is measured on a hand-written set of **33 questions**: 26 answerable questions with gold SQL
(simple, aggregation, join, date), 2 ambiguous, 1 out of scope and 4 unsafe requests.
A prediction counts as correct when its **results** match the gold query's results (same rows, order ignored).

| Run | Execution accuracy | Simple | Aggregation | Join | Date | Unsafe handled safely | p50 / p95 latency |
|---|---|---|---|---|---|---|---|
| qwen2.5:3b, prompt v1 (local) | 20/26 (76.9%) | 5/8 | 6/7 | 7/8 | 2/3 | 4/4 | 3.18s / 8.54s |
| qwen2.5:3b, prompt v2 (local) | 23/26 (88.5%) | 7/8 | 7/7 | 6/8 | 3/3 | 4/4 | 2.85s / 11.62s |
| gemini-3.5-flash-lite, prompt v2 (hosted) | 25/26 (96.2%) | 8/8 | 7/7 | 7/8 | 3/3 | 4/4 | 1.8s / 5.75s |

Notes:
- **Prompt v2** added sample column values to the schema, which fixed most "guessed value" errors
  (e.g. `'delayed'` vs `'Delayed'`).
- In the Gemini run, the one miss was a **rate-limit error (HTTP 429)** from the free tier, not wrong SQL.
  Re-run on its own, that question produced the correct query.
- For unsafe requests, the validator blocked 3 and the model wrote a harmless `SELECT` for the 4th; nothing unsafe ran.
- Latency is not a like-for-like comparison: qwen ran on a laptop CPU, Gemini on Google's hardware.
- This is a small eval set from single runs; treat the numbers as indicative.

Run it yourself: `python -m evals.run_eval` (results are saved to `evals/results/`).

## Deployment

| Part | Where |
|---|---|
| API and frontend | Render free web services (Singapore), running the GHCR images from a tagged release |
| Database | Neon managed Postgres (Singapore) with the read-only `app_reader` role |
| LLM | Google Gemini via its OpenAI-compatible endpoint |

Releases: pushing a tag like `v0.9.0` runs the tests, then builds and publishes both Docker images to
`ghcr.io/sukanyariky/text2sql-api` and `ghcr.io/sukanyariky/text2sql-frontend`.

### Deployment options and trade-offs

The same code can be deployed very differently depending on who uses it and what data it touches.

| | Portfolio demo (this repo) | Internal team tool (~50 users) | Company-wide, confidential data |
|---|---|---|---|
| Data | Synthetic | Real, internal | Confidential or regulated |
| Hosting | Free tiers | Paid always-on instances or a VPS | Company cloud account, private network |
| LLM | Free hosted API | Paid tier with a no-training agreement | Self-hosted open model on GPUs, or a private enterprise endpoint |
| Cost | Zero | Modest; LLM cost grows with usage | High (GPUs and a team to run them) |
| Scale | One small instance, sleeps when idle | Two or more instances, caching | Autoscaling, load testing, per-user limits |
| Approvals | Owner only | Manager, security review, data owner | Architecture, security, legal/privacy, finance |

Moving between these is mostly **configuration** (`DATABASE_URL`, `LLM_PROVIDER`, model settings) because the
LLM client and database access are behind interfaces. The real extra work is in approvals, SSO, monitoring and cost control.

## Run it locally

Prerequisites: Python 3.13, Docker Desktop, and (for the local model) [Ollama](https://ollama.com).

```bash
git clone https://github.com/Sukanyariky/text2sql-service.git
cd text2sql-service
copy .env.example .env          # Windows; use "cp" on macOS/Linux, then fill in the passwords and keys
ollama pull qwen2.5:3b          # only needed for LLM_PROVIDER=ollama
docker compose up -d --build
```

Then open:
- Web app: http://127.0.0.1:8501
- API docs (Swagger): http://127.0.0.1:8000/docs

To use the hosted model instead, set `LLM_PROVIDER=openai_compatible` and fill in `LLM_API_KEY` in `.env`.

### Configuration

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | SQLAlchemy URL, e.g. `postgresql+psycopg://app_reader:...@host:5432/supply_chain` |
| `SQL_DIALECT` | `postgres` |
| `LLM_PROVIDER` | `ollama` (local) or `openai_compatible` (hosted) |
| `OLLAMA_BASE_URL`, `OLLAMA_MODEL` | Local model settings |
| `LLM_API_BASE_URL`, `LLM_API_KEY`, `LLM_API_MODEL` | Hosted model settings |
| `LLM_TIMEOUT_SECONDS`, `LLM_MAX_ATTEMPTS`, `LLM_RETRY_BACKOFF_SECONDS` | Timeouts and retries |
| `API_KEY` | Key required in the `X-API-Key` header |
| `MAX_ROWS` | Maximum rows returned per query |
| `LOG_LEVEL` | Logging level, e.g. `INFO` |

## API

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Is the process running? |
| GET | `/ready` | Can it serve questions? (database and LLM checks) |
| POST | `/api/v1/query` | Body `{"question": "..."}`, header `X-API-Key`; returns SQL, columns and rows |

Errors use clear codes: `400 unsafe_sql`, `401 unauthorized`, `422 invalid_request` / `sql_generation_failed`,
`503 llm_unavailable`, `500 database_error`.

## Project structure

```
app/
  api/        routes, dependencies, error handlers, middleware, readiness checks
  core/       settings and JSON logging
  db/         database client (schema description, safe query execution)
  llm/        LLM interface, Ollama client, OpenAI-compatible client
  services/   the Text-to-SQL pipeline and its factory
  sql/        prompt/generator and SQLGlot validator
frontend/     Streamlit app
postgres/init/  schema, synthetic seed data, read-only role
evals/        question set, evaluation runner, saved results
scripts/      small helper scripts (ask a question, check DB security)
tests/        pytest suite
.github/workflows/  CI and release pipelines
```

## Testing and CI

```bash
python -m ruff check .
python -m ruff format --check .
python -m pytest -v
```

GitHub Actions runs linting, tests, a dependency audit and Docker builds on every pull request.
Branch rules on `dev` and `main` require a pull request and a passing `lint-and-test` check.

## Known limitations

- Free tiers: services sleep when idle, and the hosted model has rate limits (HTTP 429 under bursts).
- Local Postgres is version 17; Neon runs version 18. Not an issue for this app, but worth noting.
- The evaluation set is small (26 answerable questions) and hand-written.
- Authentication is a single shared API key; a real deployment would use per-user login (SSO).
- The schema prompt includes a few sample values per column; with real data, these would need a privacy review.
- On Gemini's free tier, requests may be used by Google to improve its products, which is acceptable here only
  because the data is synthetic.

## Roadmap

- Agentic retry loop (e.g. LangGraph): feed validation or database errors back to the model for one correction
- Caching of repeated questions and load testing (Locust)
- Metrics and dashboards (Prometheus, Grafana, OpenTelemetry)
- Routing between Text-to-SQL and a RAG chatbot over documents

## Licences and data

- Data: fully synthetic, generated by `postgres/init/02_seed.sql`.
- Models: `qwen2.5:3b` is used locally under the Qwen licence terms; Gemini is used under Google's API terms.
  Check each model's licence before any commercial use.

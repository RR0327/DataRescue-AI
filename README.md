# DataRescue AI — Phases 1–4

**Detect · Investigate · Repair · Verify · Protect**

This source package continues the verified Phase 1 foundation. It implements the next three development phases together:

- **Phase 2 — PostgreSQL connectivity and schema inspection**
- **Phase 3 — Data profiling and deterministic quality detection**
- **Phase 4 — Evidence-based AI investigation, Gemini integration and read-only MCP tools**

The existing React + TypeScript frontend, FastAPI backend, SQLite application metadata database and ML integration boundary are preserved.

## 1. What is implemented

### Phase 2 — PostgreSQL connectivity and schema inspection

- Register PostgreSQL targets using host, port, database, username, password and SSL mode.
- Encrypt the complete target connection URL at rest with Fernet (`APP_ENCRYPTION_KEY`).
- Test database connectivity and report the authenticated database role and read-only transaction state.
- Enforce `SET TRANSACTION READ ONLY` for every PostgreSQL inspection transaction.
- Apply a configurable PostgreSQL statement timeout.
- Inspect non-system schemas, tables, views, columns, data types, nullability, defaults, primary keys, foreign keys, unique constraints, check constraints, indexes and triggers.
- Credentials and encrypted URLs are never returned by the API.

### Phase 3 — Data profiling and deterministic quality detection

- Aggregate table profiles: total rows, sampled rows, NULL count/rate, distinct count, numeric min/max/mean/median/standard deviation, text length statistics and frequency counts.
- Sensitive-looking column names are flagged and no raw sample values are returned.
- Read-only quality scans detect:
  - Missing / NULL values.
  - Exact duplicate complete rows within the sample.
  - Invalid email formats in columns whose names contain `email`.
  - Orphan records based on declared foreign keys (full-table count query).
  - User-defined business-rule violations (`not_null`, `unique`, `non_negative`, `email`, `range`).
- Store scan history, aggregate profiles and issue evidence in the application's SQLite metadata database.
- Produce a **sample-based estimated** quality score. It is not a certification or a substitute for domain-specific validation.

### Phase 4 — Investigation agent, Gemini and MCP

- Retrieve scan summaries and issue evidence for a user question.
- Produce deterministic investigation hypotheses even when no Gemini key is configured.
- Optionally call the Gemini API using `GEMINI_API_KEY` and configurable `GEMINI_MODEL`.
- Validate model evidence references against the evidence IDs actually retrieved.
- Persist investigation history and return confidence, rationale, evidence references, next checks and limitations.
- Provide read-only MCP tools for listing sources, inspecting schemas, profiling tables, listing quality findings and preparing investigation evidence.

## 2. Important safety boundaries

- The target PostgreSQL database is **not** the same as the application's SQLite metadata database.
- PostgreSQL inspection and profiling run in read-only transactions. Use a dedicated PostgreSQL account with `SELECT` privileges only as an additional security boundary.
- This build has no repair, UPDATE, DELETE, INSERT, DDL or restore endpoint. Repair proposals, simulation, human approval and controlled execution belong to later phases.
- Phase 2–4 does not yet include user authentication or multi-tenant authorization. Run the API on localhost only; do not expose it to the public internet.
- Keep `.env`, database files and API keys private. Do not commit them.
- If `APP_ENCRYPTION_KEY` is changed after saving connections, previously encrypted connection URLs cannot be decrypted. Back up this key securely.
- Profiling, duplicate checks, missing-value checks and format checks use a bounded first-N sample. Orphan checks use a full-table count query. Increase sample size carefully for large tables.
- Gemini output is a hypothesis, not a confirmed root cause. No model output is executed as SQL.

## 3. Requirements — Windows 11

Install:

- Python 3.11 or newer.
- Node.js 20.19+ or 22.12+ and npm.
- Docker Desktop (only if you want to run the bundled PostgreSQL demo database).

Check versions in PowerShell:

```powershell
python --version
node --version
npm --version
docker --version
```

## 4. Start the bundled PostgreSQL demo database

From the project root (`DataRescueAI`):

```powershell
docker compose up -d postgres-demo
docker compose ps
```

Wait until the `postgres-demo` service reports `healthy`.

The demo database is initialized with sample customers and orders, including missing and invalid values, exact duplicate event rows, and a legacy orphan foreign-key example. The separate login for DataRescue AI is read-only:

| Setting | Value |
|---|---|
| Host | `localhost` |
| Port | `5434` |
| Database | `datarescue_demo` |
| Username | `datarescue_reader` |
| Password | `reader_dev_only` |
| SSL mode | `prefer` |

These are local demo credentials only. Do not reuse them in production.

## 5. Configure and start the backend

Open PowerShell in the project root:

```powershell
cd backend
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
```

Generate an encryption key:

```powershell
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Copy the generated value into `backend\.env` as `APP_ENCRYPTION_KEY=...`. Keep the same key for future runs. Leave `GEMINI_API_KEY` blank if you want to use deterministic investigation without Gemini.

Start the API:

```powershell
uvicorn app.main:app --reload
```

Open:

- API root: `http://127.0.0.1:8000/`
- Swagger UI: `http://127.0.0.1:8000/docs`
- Health: `http://127.0.0.1:8000/api/v1/health`
- Dashboard summary: `http://127.0.0.1:8000/api/v1/dashboard/summary`

The application metadata database is `backend\datarescue.db` (created automatically). Target PostgreSQL data is not copied into this SQLite file.

## 6. Start the frontend

Open a second PowerShell terminal in the project root:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
npm run dev
```

Open the Vite URL, normally `http://localhost:5173`.

In **Data sources**, enter the demo PostgreSQL settings above and save. Click **Test**. Then inspect the schema, profile a table, run a scan and submit an investigation question.

## 7. Backend tests

From the project root:

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python -m compileall app tests
pytest -q
```

The automated suite includes Phase 1 regression tests, credential encryption, connection validation, schema inspection against a local test database, aggregate profiling, deterministic detection, and investigation fallback. The live PostgreSQL test is skipped unless `POSTGRES_TEST_URL` is set.

To run the optional live PostgreSQL integration check against the demo container:

```powershell
$env:POSTGRES_TEST_URL = "postgresql+psycopg://datarescue_reader:reader_dev_only@localhost:5434/datarescue_demo?sslmode=prefer"
pytest -q
Remove-Item Env:POSTGRES_TEST_URL
```

## 8. MCP server

After installing `backend\requirements.txt`, run from `backend` with the virtual environment activated:

```powershell
python -m app.mcp.server
```

The MCP server uses standard input/output transport and exposes only these read-only tools:

1. `list_data_sources`
2. `inspect_database_schema`
3. `profile_database_table`
4. `list_quality_findings`
5. `prepare_investigation_evidence`

Configure the MCP client to launch this command in the `backend` directory and provide the same environment variables as the API. Do not share the `.env` file or database password with untrusted clients.

## 9. Main API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/v1/health` | Application metadata DB health |
| `GET` | `/api/v1/dashboard/summary` | Dashboard metrics |
| `GET` | `/api/v1/connections` | List target connections (no credentials) |
| `POST` | `/api/v1/connections` | Save encrypted PostgreSQL connection |
| `POST` | `/api/v1/connections/{id}/test` | Test read-only connection |
| `GET` | `/api/v1/connections/{id}/schema` | Inspect database schema |
| `POST` | `/api/v1/connections/{id}/profile` | Profile a table |
| `POST` | `/api/v1/connections/{id}/scans` | Run a quality scan |
| `GET` | `/api/v1/connections/{id}/scans` | List scan history |
| `GET` | `/api/v1/connections/{id}/issues` | List findings |
| `POST` | `/api/v1/rules` | Create a business rule |
| `GET` | `/api/v1/rules` | List business rules |
| `POST` | `/api/v1/investigations` | Run evidence-based investigation |
| `GET` | `/api/v1/investigations` | List investigation history |

## 10. Phase 2–4 verification checklist

- [ ] Backend starts and `/api/v1/health` reports `ok`.
- [ ] PostgreSQL demo container is healthy.
- [ ] A PostgreSQL source can be saved without exposing its password in the API response.
- [ ] Connection test reports `transaction_read_only: true`.
- [ ] Schema inspection shows `customers` and `orders`, their columns and the declared foreign key.
- [ ] Profiling `customers` shows three records and one missing email in the sample.
- [ ] A quality scan reports missing values and invalid email format.
- [ ] A quality scan detects the repeated order row only when the full row is identical; duplicate business keys are not automatically treated as duplicate complete rows.
- [ ] Investigation returns evidence IDs and limitations; without a Gemini key it uses deterministic analysis.
- [ ] MCP server starts and lists only read-only tools.
- [ ] No target database records are modified during any of these checks.

## 11. Next development batch

After Phases 2–4 are verified, the next batch should cover:

- **Phase 5 — Repair proposals, sandbox simulation and human approval.**
- **Phase 6 — Controlled repair execution, post-repair verification and audit evidence.**

Trained-model integration, continuous monitoring, reporting, security hardening and deployment remain later work and must use the real model contract and tested dependencies rather than guessed interfaces.

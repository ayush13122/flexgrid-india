# Backend API Architecture — FlexGrid India

**Status:** Milestone 0 Design Specification (Implementation starts M7; core rules in [API Guidelines](api-guidelines.md))  
**Related:** [System Architecture](../architecture/system-architecture.md) | [Database Schema](../architecture/database-schema.md) | [Security Plan](../security/security-baseline.md)

---

## 1. Framework & Service Structure

FlexGrid India uses **FastAPI** (Python 3.11+, Pydantic v2, SQLAlchemy 2.x async/sync sessions) organized as a modular monolith under `/api/v1`:

```text
backend/
  app/
    main.py                 # FastAPI app factory, CORS, request-ID & error middleware
    core/                   # Config (.env), security/JWT, logging, dependencies
    modules/
      auth/                 # Login, token refresh, org membership & RBAC guards
      sources/              # DataSource registry, IngestionRun, missing-report manifest
      grid_intel/           # Mode A regional queries, weather joins, curtailment vs TRAS-Down
      plants/               # Mode B Plant, PlantScenario, CSV/XLSX upload & validation
      bess/                 # Deterministic simulator & MILP optimizer (OR-Tools candidate / SciPy fallback) job endpoints
      finance/              # Financial assumptions, gross vs net cash flows, comparison
      forecasts/            # Chronological ML forecast runs & interval prediction serving
      copilot/              # Gemini RAG + allow-listed deterministic tool execution
      exports/              # Power BI curated CSV/Parquet & reproducible report exports
    workers/                # Async background_job runner (PDF parsing, MILP, ML)
```

---

## 2. API Endpoint Inventory (`/api/v1`)

| Domain | Method & Path | Purpose | Auth Scope |
|---|---|---|---|
| **Health** | `GET /api/v1/health/live`, `GET /api/v1/health/ready` | Liveness & PostgreSQL connectivity checks | Public |
| **Auth** | `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `GET /api/v1/auth/me` | User authentication & active organization context | Public / Authenticated |
| **Sources & Provenance** | `GET /api/v1/sources`, `GET /api/v1/sources/{id}/runs`, `GET /api/v1/sources/curtailment-manifest` | List source metadata, ingestion runs, and Grid-India missing/mismatched PDF manifest | Public (Mode A) / Admin |
| **Grid Intelligence (Mode A)** | `GET /api/v1/grid/regions`, `GET /api/v1/grid/observations` | Paginated regional demand, solar, wind time series (`UTC` + unit + `measured` tag) | Public / Analyst |
| **Curtailment & TRAS-Down** | `GET /api/v1/grid/curtailment-evidence`, `GET /api/v1/grid/tras-down` | Separate endpoints for documented VRE curtailment vs. `TRAS-Down` with `source_file_id` links | Public / Analyst |
| **Flexibility Screening** | `POST /api/v1/grid/flexibility-screening` | Deterministic surplus-risk screening with explicit configurable thermal minimum & ramp inputs (`simulated`) | Analyst |
| **Weather Context** | `GET /api/v1/weather/observations` | NASA POWER (`UTC`) / ERA5 historical covariates explicitly tagged `is_reanalysis=true` | Public / Analyst |
| **Forecasts** | `GET /api/v1/forecasts/models`, `POST /api/v1/forecasts/query` | Return chronological `forecast_run` metadata, baseline comparison, horizon, and `forecast_prediction` (`estimated`) series | Analyst |
| **Plants & Uploads (Mode B)** | `GET/POST /api/v1/plants`, `POST /api/v1/scenarios`, `POST /api/v1/scenarios/{id}/uploads` | Tenant-scoped plant CRUD, scenario setup, and validated CSV/XLSX telemetry + IEX CSV uploads | Developer (Org-scoped) |
| **BESS & Finance** | `POST /api/v1/scenarios/{id}/optimize`, `GET /api/v1/jobs/{job_id}`, `GET /api/v1/scenarios/{id}/results` | Freeze `scenario_input_snapshot`, enqueue `background_job`, poll job status/progress, and return dispatch intervals & gross/net financial comparison | Developer (Org-scoped) |
| **Exports & BI** | `POST /api/v1/exports/powerbi`, `GET /api/v1/reports/{id}` | Generate curated CSV/Parquet BI packages and assumption-locked JSON/Markdown/PDF reports | Analyst / Developer |
| **AI Copilot** | `POST /api/v1/copilot/query` | Grounded Q&A returning answer, tool-call provenance, cited `scenario_id`/`source_file_id`, and caveats | Authenticated |

---

## 3. Mandatory Response Envelope & Error Contract

### Provenance & Classification Envelope
Every numerical endpoint returns explicit metadata alongside `data`:
```json
{
  "request_id": "req_01J...",
  "output_classification": "simulated",
  "unit": "MWh",
  "timezone": "UTC",
  "interval_minutes": 60,
  "provenance": {
    "scenario_id": "...",
    "scenario_input_snapshot_id": "...",
    "source_file_ids": ["..."],
    "uses_illustrative_data": false
  },
  "data": []
}
```

### Standard Error Schema (`RFC 7807`-inspired)
All `4xx`/`5xx` errors return structured JSON without stack traces:
```json
{
  "request_id": "req_01J...",
  "error_code": "UNIT_MISMATCH",
  "message": "Uploaded column unit 'kWh' requires interval_minutes to convert to average MW.",
  "details": [{"field": "interval_minutes", "issue": "missing"}]
}
```

---

## 4. Async Jobs & Concurrency Pattern

- **Interactive Queries (`< 500 ms`):** Served directly by FastAPI using indexed PostgreSQL queries and cursor/offset pagination (`limit <= 2000` intervals per page).
- **Heavy Compute (`> 2 s`):** Grid-India PDF batch parsing, ML training, and BESS MILP optimization return `202 Accepted` with a `job_id` backed by the `background_job` table (tracking `organization_id`, `job_type`, `status`, `progress_pct`, `input_refs_json`, `output_refs_json`, and `error_detail`), executed by background worker processes so API event loops remain responsive.

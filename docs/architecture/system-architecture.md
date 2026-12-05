# System Architecture — FlexGrid India

**Status:** M0 approved; implementation follows the milestone roadmap.  
**Related:** [PRD](../product/PRD.md) | [SRS](../product/SRS.md) | [Data Model](data-model.md) | [Backend API](../api/backend-api-architecture.md) | [Frontend](frontend-architecture.md) | [AI Copilot](ai-chatbot-architecture.md)

---

## 1. Architectural Style & Core Principles

FlexGrid India follows a **Modular Monolith** architecture backed by PostgreSQL, an asynchronous worker pool for heavy batch/compute tasks, and a Next.js TypeScript frontend.

### Guiding Principles
1. **Modular Monolith First:** Keep domain modules (`ingestion`, `quality`, `analytics`, `ml`, `optimization`, `finance`, `copilot`, `auth`) cleanly separated via typed Python interfaces inside one deployable backend codebase. Split into independent microservices only if scaling bottlenecks justify operational overhead.
2. **Source Adapter Isolation:** External source quirks (Grid-India PDF layouts, NASA POWER JSON schemas, Mendeley Excel tabs, CEA portals, user-uploaded IEX/plant CSVs) remain confined inside source adapters; canonical domain pipelines never depend on raw source formats.
3. **Immutable Raw Landing:** Raw files (PDFs, Excel workbooks, CSV uploads) live in local `data/raw/` (dev) or object storage (prod) outside PostgreSQL rows and Git, indexed by SHA-256 checksum in `source_file`.
4. **Deterministic Core vs. Probabilistic/LLM Layers:** Deterministic BESS physics, MILP optimization, and INR financial calculations run in pure, unit-tested Python modules. Neither ML models nor the Gemini AI copilot may override physical constraints or invent numerical outputs.
5. **Explicit Provenance & Output Tagging:** Every dataset, API payload, UI widget, and copilot citation tags metrics as `measured`, `calculated`, `estimated`, or `simulated`.
6. **Batch-First Processing:** MVP operates on scheduled/on-demand batch ingestion and scenario runs; real-time streaming telemetry is intentionally excluded.

---

## 2. High-Level System Architecture Diagram

```mermaid
flowchart TB
  subgraph Sources["External & User Data Sources"]
    GI["Grid-India Daily VRE PDFs (SPA Portal)"]
    MD["Mendeley Hourly Dataset (Workbook Audit Required)"]
    CEA["CEA Daily & Monthly Generation Reports"]
    WX["NASA POWER UTC API & ERA5 Reanalysis"]
    EX["IEX RTM 15-Min CSV (User Export / Authorized Feed)"]
    UP["User Plant CSV/XLSX Telemetry & Assumptions"]
  end

  subgraph Ingestion["Ingestion, Validation & Storage"]
    SCH["Batch Scheduler / Monthly Worker"]
    RAW["Immutable Raw Storage (data/raw or Object Store)"]
    PARSE["Isolated Source Adapters & PDF Extractors"]
    QA["Schema, Internal-Date, Unit & Quality Engine"]
    MANIFEST["Missing-Report & Checksum Manifest"]
  end

  subgraph Core["FlexGrid Modular Monolith & Compute"]
    PG[("PostgreSQL (Canonical & Scenario Store)")]
    API["FastAPI Application (/api/v1)"]
    ANALYTICS["SQL Views & Regional Analytics"]
    ML["ML Forecasting Engine (Chronological Splits)"]
    OPT["BESS Simulator & MILP Optimizer"]
    FIN["Financial Feasibility Calculator (INR)"]
    RAG["Grounded AI Copilot (Gemini + Allow-listed Tools)"]
  end

  subgraph Presentation["Client, BI & Operations"]
    UI["Next.js + TypeScript + Tailwind UI"]
    BI["Power BI (Curated CSV/Parquet & Read-Only Views)"]
    OBS["Structured Logs, Metrics & Audit Trail"]
  end

  GI --> SCH
  MD --> SCH
  CEA --> SCH
  WX --> SCH
  EX --> RAW
  UP --> RAW

  SCH --> RAW --> PARSE --> QA --> PG
  PARSE --> MANIFEST --> PG
  RAW --> PARSE

  PG --> API
  PG --> ANALYTICS
  API --> ML
  API --> OPT
  OPT --> FIN
  API --> RAG

  UI <--> API
  ANALYTICS --> BI
  SCH --> OBS
  API --> OBS
```

---

## 3. End-to-End Request & Compute Flow (Mode B Scenario Execution)

```mermaid
sequenceDiagram
  actor User as Plant Developer
  participant UI as Next.js Frontend
  participant API as FastAPI (/api/v1)
  participant QA as Upload Validator
  participant PG as PostgreSQL
  participant Worker as Async Compute Worker
  participant OPT as BESS Simulator & Optimizer
  participant FIN as Financial Calculator

  User->>UI: Upload plant CSV + BESS & financial inputs
  UI->>API: POST /api/v1/scenarios/{id}/uploads
  API->>QA: Validate MIME, size, encoding, units, timestamps
  QA-->>API: Validation report (or 422 errors)
  API->>PG: Persist validated EnergyObservations (UTC)
  User->>UI: Run BESS sizing & dispatch comparison
  UI->>API: POST /api/v1/scenarios/{id}/optimize
  API->>PG: Freeze immutable scenario_input_snapshot & create background_job (queued)
  API-->>UI: 202 Accepted (job_id)
  Worker->>PG: Load scenario_input_snapshot, observations, tariff/price series
  Worker->>OPT: Solve MILP dispatch & verify via deterministic simulator
  OPT-->>Worker: Verified DispatchIntervals + energy balance check
  Worker->>FIN: Compute gross vs net cash flows, NPV, IRR, LCOS, payback
  FIN-->>Worker: FinancialResult (INR)
  Worker->>PG: Persist BatteryConfiguration, DispatchIntervals, FinancialResult & update background_job
  UI->>API: GET /api/v1/jobs/{job_id}
  API-->>UI: Completed results with scenario_input_snapshot_id & "simulated" tags
```

---

## 4. Layer-by-Layer Responsibilities

| Layer | Responsibility | Key Interfaces / Boundaries |
|---|---|---|
| **1. Source Adapters** | Fetch/read raw files from Grid-India, Mendeley, CEA, NASA POWER (`time-standard=UTC`), ERA5, and user-uploaded IEX/plant CSVs | Pure adapter per source; retries, timeouts, rate limits, no business logic |
| **2. Raw Landing & Manifest** | Store immutable raw artifacts by SHA-256 checksum; track missing dates/reports explicitly | `source_file` table + filesystem/object storage |
| **3. Parsing & Extraction** | Convert PDF tables, Excel sheets, CSVs, and JSON payloads into intermediate typed records | Records `parser_version`; validates PDF internal report date vs. filename |
| **4. Quality & Normalization** | Normalize timestamps to `UTC` (retaining source offset & `interval_minutes`), enforce explicit units, run physical range/duplicate checks | Logs anomalies to `data_quality_issue` with `quality_flag` |
| **5. Canonical PostgreSQL Store** | Persist normalized time series, curtailment vs. `TRAS-Down` tables, plant scenarios, simulations, and RBAC entities | SQLAlchemy + Alembic migrations; tenant isolation via `organization_id` |
| **6. SQL Analytics & BI Export** | Materialize regional KPIs, completeness reports, and Power BI views/Parquet exports | Read-only SQL views + curated export pipeline |
| **7. ML Forecasting & Risk** | Train/evaluate chronological models (Scikit-learn, LightGBM/XGBoost) against persistence baselines | Chronological splitter, leakage guard, model card metadata |
| **8. BESS Simulator & Optimizer** | Deterministic physics simulator + MILP/LP optimizer (`OR-Tools` candidate vs. `SciPy HiGHS` fallback evaluated in M6) | Enforces solar/grid charge separation, SOC, RTE boundary, C-rate, cycle limits, degradation, POI export/import caps |
| **9. Financial Model** | Deterministic INR cash-flow engine separating gross shifted value from net returns | Returns NPV, IRR, LCOS, payback + immutable `scenario_input_snapshot_id` |
| **10. FastAPI & Grounded Copilot** | Versioned REST API (`/api/v1`), Pydantic contracts, JWT/RBAC auth, Gemini RAG + deterministic tool calling | Every numerical endpoint tags `measured`/`calculated`/`estimated`/`simulated` |
| **11. Next.js Frontend** | Mode A (Grid Intelligence) & Mode B (Plant Feasibility) UI, upload mapper, comparison charts, copilot drawer | Strict TypeScript API client; displays provenance & uncertainty |

---

## 5. Technology Stack & Dependency Recommendations (M0 Baseline)

> **Policy:** No dependencies are installed during Milestone 0. Below is the justified stack for M1–M9 implementation.

| Domain | Recommended Stack | Architectural Justification |
|---|---|---|
| **Frontend** | Next.js (App Router), TypeScript, Tailwind CSS, Recharts/ECharts (or Plotly), TanStack Query | Type-safe SaaS UI, SSR/CSR flexibility, responsive Tailwind styling, clear time-series and dispatch charting |
| **Backend API** | Python 3.11+, FastAPI, Pydantic v2, Uvicorn, SQLAlchemy 2.x, Alembic, Psycopg 3 | Async/typed REST APIs, automatic OpenAPI docs, strict schema/unit validation, clean DB migrations |
| **Database** | PostgreSQL 16+ (TimescaleDB optional later if volume grows) | ACID transactions, relational tenancy + time-series indexing, native `timestamptz` & `jsonb` |
| **ETL & PDF Parsing** | `httpx`, `tenacity`, `pandas`, `numpy`, `pyarrow`, `openpyxl`, `pdfplumber` / `pymupdf` (evaluated in M1) | Retries/timeouts, Parquet exports for Power BI, multi-layout PDF table extraction |
| **Machine Learning** | `scikit-learn`, `lightgbm`, `xgboost`, `pvlib` (solar geometry), `shap` | Proven on tabular hourly RE/weather forecasting (aligned with `Solar-Forecasting` lessons) |
| **Optimization** | **Proposed Candidate:** `ortools` (`MathOpt` / `MPSolver` interfaces, verifying bundled backends in target env); **Benchmark/Fallback:** `scipy.optimize.milp` (`HiGHS`) — *see [BESS Optimization Strategy](../optimization/bess-and-financial-optimization.md)* | Candidate MILP/LP library (`ortools`) benchmarked in M6 against SciPy's built-in `HiGHS` solver; availability of `MathOpt` `HiGHS` vs. `CBC`/`SCIP` verified per environment |
| **AI Copilot** | `google-genai` (Gemini API), `pgvector` (or lightweight metadata/doc RAG index) | Native Gemini tool calling + single-DB vector/text retrieval over approved docs |
| **BI** | Power BI Desktop connecting to curated CSV/Parquet exports and read-only PostgreSQL views | Zero-friction executive & analyst BI without prematurely coupling production DB |
| **Testing & Quality** | `pytest`, `httpx` (TestClient), `ruff`, `mypy`, Vitest / React Testing Library, Playwright | Full pyramid from physics invariants & leakage tests to API & E2E UI flows |
| **Infrastructure** | Docker, Docker Compose, GitHub Actions, managed Postgres + containerized API + Vercel/cloud frontend | Reproducible local dev, automated CI gates, straightforward cloud promotion |

---

## 6. Trust Boundaries & Security Controls

1. **External Sources Boundary:** Treat all external portals, PDFs, spreadsheets, and APIs as untrusted input; parse defensively, validate dates/units, and isolate parser crashes inside worker jobs.
2. **User Upload Boundary:** Validate file extension, MIME type, byte limit, encoding, and column mapping before persistence; sanitize CSV formula injection (`=`, `+`, `-`, `@`) on exports.
3. **Tenant Isolation Boundary:** Enforce `organization_id` authorization on all Mode B plant queries, uploads, simulations, and AI tool calls.
4. **LLM / Copilot Boundary:** Gemini operates strictly through allow-listed read-only tools and approved documentation RAG. Prompt inputs cannot execute arbitrary SQL, mutate state, or bypass tenant checks.
5. **Secrets Boundary:** Credentials (`DATABASE_URL`, `GEMINI_API_KEY`, JWT signing keys) live exclusively in ignored `.env` files locally and secret managers in cloud deployments.

---

## 7. Deployment Evolution Path

- **Stage 1 (Local Dev, M1–M7):** Docker Compose (`postgres` + local object directory `data/`) + local FastAPI + local Next.js dev server.
- **Stage 2 (Staging / Portfolio Demo, M8–M9):** Containerized FastAPI + async worker, managed PostgreSQL with automated backups, hosted Next.js frontend, S3-compatible object store for raw PDFs/uploads, scheduled monthly ingestion job, and verified restore drill.

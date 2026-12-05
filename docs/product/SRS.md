# Software Requirements Specification (SRS) — FlexGrid India

**Status:** M0 approved; implementation and verification are scheduled in later milestones.  
**Parent Document:** [PRD](PRD.md)  
**Related:** [System Architecture](../architecture/system-architecture.md) | [API Guidelines](../api/api-guidelines.md) | [Security Plan](../security/security-baseline.md)

---

## 1. System Context & Boundaries

FlexGrid India is architected as a modular SaaS platform comprising:
- **Web Client:** Next.js (TypeScript, Tailwind CSS) single-page/SSR application for Mode A (Grid Intelligence), Mode B (Plant Feasibility), scenario comparisons, and grounded AI copilot interaction.
- **API & Application Core:** Python FastAPI modular monolith serving RESTful `/api/v1` endpoints, input validation, authentication/authorization, and orchestration.
- **Asynchronous Workers:** Batch ETL ingestion, PDF parsing, ML training/inference, and BESS MILP optimization jobs isolated from interactive HTTP request threads.
- **Relational & Time-Series Store:** PostgreSQL storing provenance metadata, audited observations, plant scenarios, BESS configurations, dispatch intervals, financial snapshots, and user/organization tenancy.
- **Object / File Landing Storage:** Local filesystem (`data/raw/`, `data/interim/`, `data/processed/`, ignored by Git) in development; S3-compatible object storage in cloud deployment for immutable raw PDFs, workbooks, and user CSV uploads.
- **Analytics & BI Layer:** Curated PostgreSQL read-only views and versioned CSV/Parquet export packages consumable by Power BI.
- **Grounded AI Service:** Gemini API orchestrating RAG retrieval over approved documentation/metadata and allow-listed deterministic backend tool calls.

---

## 2. User Classes & Permissions

| User Class | Description | Permitted Capabilities |
|---|---|---|
| **Demo Visitor** | Unauthenticated or public-sandbox user | Browse approved public regional datasets (Mode A), inspect sample curtailment evidence, run read-only illustrative demo scenarios; cannot upload private plant files or trigger ingestion |
| **Analyst** | Organization member with analytical rights | Query Mode A regional/weather/market data, run flexibility screening, create read/write analyses, export Power BI datasets and reports, query AI copilot |
| **Plant Developer / Operator** | Organization member managing assets | All Analyst capabilities + create/edit/delete organization-scoped `Plant` and `PlantScenario` records, upload plant telemetry and user-exported IEX CSVs, run BESS sizing/dispatch/financial simulations |
| **Administrator** | Platform or organization admin | Manage `DataSource` configurations, trigger/monitor `IngestionRun` jobs, review `DataQualityIssue` logs, manage users/roles/memberships |

---

## 3. Functional Requirements

### 3.1 Data Governance & Ingestion (`FR-01` – `FR-07`)

| ID | Requirement | Priority | Verification Method |
|---|---|---|---|
| **FR-01** | **Source Registry & Ingestion Audit:** Maintain a `data_source` catalog recording publisher, URL, retrieval UTC timestamp, licence/terms, timezone, granularity, and attribution. Every ingestion executes inside an `ingestion_run` with SHA-256 file checksums, idempotency keys, retries, timeouts, rate limits, and structured logs. | Must | Unit & integration tests for duplicate file checksum skipping and run audit logging |
| **FR-02** | **Regional Demand & Generation Ingestion:** Ingest verified regional electricity demand, solar, and wind generation (e.g., Mendeley dataset post-workbook audit and CEA reports) via isolated source adapters into canonical `energy_observation` rows without fabricating missing intervals. | Must | Parser fixture tests + DB row-count & unit verification |
| **FR-03** | **Historical Weather & Irradiance Ingestion:** Fetch hourly meteorological/solar parameters via NASA POWER Hourly API explicitly specifying `time-standard=UTC` (overriding API's `LST` default) and batching <=15 parameters per call; support ERA5 adapter where access is configured. Label all reanalysis data explicitly as historical, not operational forecasts. | Must | Adapter unit tests verifying `time-standard=UTC`, parameter batching, and coordinate storage |
| **FR-04** | **Compliant Market-Price Ingestion:** Ingest 15-minute market price observations (`INR/MWh`) primarily from user-uploaded IEX CSV exports or explicitly authorized feeds. Do not perform unauthorized bulk scraping of copyright-restricted portals. | Must | CSV parser tests validating 96-block/day structure, `INR/MWh` units, and attribution metadata |
| **FR-05** | **Grid-India Daily VRE Monthly Downloader & PDF Parser:** Support automated monthly download workflows and multi-layout PDF table extraction for Grid-India Daily VRE reports. Preserve original PDFs immutably; validate the **internal date printed inside each PDF** against filename/portal date; record missing or unparseable days in a missing-report manifest without fabricating records. | Must | Fixture tests across varied PDF layouts, internal-vs-filename date mismatch detection, and missing-day logging |
| **FR-06** | **Curtailment vs. TRAS-Down Separation:** Store documented VRE curtailment (`curtailment_evidence`) and ancillary `TRAS-Down` dispatch (`tras_down_record`) in distinct tables/categories. Never aggregate `TRAS-Down` as total renewable curtailment or equate modelled surplus risk with measured curtailment. | Must | Schema constraints + API response assertion tests |
| **FR-07** | **Configurable Data-Quality Engine:** Run automated checks (missingness %, duplicate timestamps, negative/physical bounds, interval continuity, unit compatibility) and log anomalies in `data_quality_issue` with `quality_flag` (`valid`, `suspect`, `missing`, `corrected`). | Must | Quality rule unit tests covering negative power, gaps, and duplicate timestamps |

### 3.2 Grid Intelligence & Analytics (`FR-08`)

| ID | Requirement | Priority | Verification Method |
|---|---|---|---|
| **FR-08** | **Regional Queries, Flexibility Screening & BI Exports:** Provide filtered regional time-series queries, configurable net-load/flexibility screening (with user/source-backed thermal minimum operating levels and ramp rates—never a hardcoded 55% coal minimum), and curated CSV/Parquet exports + documented PostgreSQL views for Power BI. | Must | SQL view tests, export schema checks, parameter validation tests |

### 3.3 Plant Feasibility, BESS & Financial Modeling (`FR-09` – `FR-12`)

| ID | Requirement | Priority | Verification Method |
|---|---|---|---|
| **FR-09** | **Plant Scenarios & Validated Uploads:** Allow users to create tenant-scoped `Plant` and `PlantScenario` definitions and upload CSV/XLSX telemetry with explicit column mapping, unit selection, timezone declaration, and validation error feedback. Clearly watermark illustrative/synthetic templates when real plant telemetry is absent. | Must | Upload validation tests (MIME/size/schema/unit checks) and tenant isolation tests |
| **FR-10** | **Deterministic BESS Simulation:** Simulate interval-by-interval battery operation preserving solar conservation, explicit solar-vs-grid charging, auxiliary/site loads, POI export and import limits, configurable simultaneous POI I/O policy, charge/discharge exclusivity, separate one-way charge/discharge efficiencies (never double-applying RTE), SOC min/max/initial bounds, ramping, cycle limits, and degradation. | Must | Physics invariant tests (solar conservation, grid-charge SOC gain, zero grid-import pass-through, SOC recurrence, capacity cap) |
| **FR-11** | **BESS Sizing & Dispatch Optimization:** Formulate and solve deterministic LP/MILP BESS dispatch and multi-configuration sizing sweeps (comparing candidate `MW`/`MWh` pairs and solar-only vs. grid-charging scenarios) using the candidate solver (`OR-Tools` benchmarked against `SciPy HiGHS` in M6), cross-checked against the deterministic simulator and frozen in `scenario_input_snapshot`. | Must | Solver-vs-simulator reconciliation tests and optimality/feasibility edge cases |
| **FR-12** | **Transparent Financial Feasibility:** Compute gross arbitrage/shifted-energy value separately from net cash flow, accounting for CAPEX, fixed/variable OPEX, degradation/augmentation or replacement costs, applicable tariff/market price, discount rate, tax/depreciation assumptions, NPV, IRR, LCOS, and payback period. Every output must return the complete assumption snapshot. | Must | Deterministic financial unit tests reproducing NPV/IRR/payback from inputs |

### 3.4 ML Forecasting & Grounded AI Copilot (`FR-13` – `FR-16`)

| ID | Requirement | Priority | Verification Method |
|---|---|---|---|
| **FR-13** | **Forecasting & Risk Models:** Train and serve time-series forecasting models (e.g., regional demand, solar/wind generation) using strict **chronological train/validation/test splits**, persistence/seasonal baselines, and target-leakage checks. Serve curtailment/flexibility risk predictions **only** if verified labelled training data exists; otherwise expose deterministic scenario screening clearly labelled `simulated`. | Should | Leakage unit tests, chronological split assertions, baseline benchmark checks |
| **FR-14** | **Grounded AI Copilot:** Integrate Gemini API with RAG over FlexGrid docs/source metadata and allow-listed read-only tool calls to backend deterministic calculators/queries. All numerical claims must cite tool outputs, `scenario_id`/`source_file_id`, units, and output classification; refuse to invent missing data. | Should | Prompt-injection/refusal tests and tool-grounding evaluation suite |
| **FR-15** | **Authentication & Multi-Tenant Authorization:** Enforce authenticated access and organization-scoped authorization (`organization_id` membership checks) on all private plant uploads, scenarios, simulations, and AI tool calls. | Must | API authorization tests verifying 401/403 on unauthenticated or cross-tenant access |
| **FR-16** | **Reproducible Report Exports:** Generate downloadable JSON/CSV/Markdown/PDF scenario summaries embedding dataset IDs, `transformation_version`, solver/model version, assumptions, and disclaimers. | Should | Snapshot export round-trip tests |

---

## 4. Non-Functional Requirements

| ID | Category | Requirement | Target / Criterion |
|---|---|---|---|
| **NFR-01** | **Time Semantics** | Store all timestamps in `UTC` (`timestamptz`) alongside `original_timestamp_raw`, `source_timezone`, and `interval_minutes` (`15`, `60`, etc.). Never silently drop DST or IST (`+05:30`) offsets. | 100% of time-series tables retain UTC + source offset + interval length |
| **NFR-02** | **Unit Integrity** | Store explicit `unit` strings (`MW`, `MWh`, `kW`, `kWh`, `INR/MWh`, `W/m^2`, `MJ/m^2`) and never silently coerce incompatible units (e.g., power vs. energy). | Zero implicit unit conversions; API rejects mismatched unit schemas (`422`) |
| **NFR-03** | **Provenance & Auditability** | Every curated observation and simulation result traces to `ingestion_run_id` / `source_file_id` or `plant_scenario_id` + immutable `scenario_input_snapshot_id`. | 100% lineage coverage on curated tables |
| **NFR-04** | **Idempotency** | Re-running ingestion for the same source file checksum or date range must not duplicate rows. | Zero duplicate intervals on repeated ingestion runs |
| **NFR-05** | **Security** | Secrets stored solely in `.env` (gitignored) or cloud secret managers; uploads scanned/validated by extension, MIME, size, and encoding; PDF/XLSX parsed in restricted contexts without executing macros/scripts. | Zero secrets in Git; 100% upload validation |
| **NFR-06** | **API Performance** | Regional time-series queries (1-year hourly window) return within interactive SLA; heavy PDF parsing, ML, and MILP jobs execute asynchronously with job status polling. | `< 500 ms` p95 for indexed regional queries; async job pattern for `> 2 s` tasks |
| **NFR-07** | **Availability & Backup** | Health-check endpoints (`/health/live`, `/health/ready`), structured logs, and documented PostgreSQL + object storage backup/restore drills before production deployment. | Verified backup/restore runbook in M9 |
| **NFR-08** | **Testability & CI** | Automated Pytest (unit, parser, physics, leakage, API), frontend unit/E2E tests, and linting run in GitHub Actions on every PR. | Zero failing CI gates on `main` |
| **NFR-09** | **Accessibility & UX** | Responsive Next.js UI supporting desktop and tablet viewports, keyboard navigation, color-blind-safe chart palettes, and unambiguous evidence badges. | WCAG AA contrast compliance on core views |

---

## 5. System Invariants & Domain Entities

### Core Domain Entities (24 Entities)
`DataSource`, `IngestionRun`, `SourceFile`, `DataQualityIssue`, `Region`, `Plant`, `EnergyObservation`, `WeatherObservation`, `MarketPriceObservation`, `CurtailmentEvidence`, `TrasDownRecord`, `PlantScenario`, `FinancialAssumption`, `ScenarioInputSnapshot`, `BatteryConfiguration`, `DispatchInterval`, `FinancialResult`, `ForecastRun`, `ForecastPrediction`, `BackgroundJob`, `Report`, `User`, `Organization`, `Membership`.

Full relationships and PostgreSQL column definitions are specified in [Data Model & ERD](../architecture/data-model.md) and [Database Schema](../architecture/database-schema.md).

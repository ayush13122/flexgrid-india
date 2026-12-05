# Product Requirements Document — FlexGrid India

**Status:** M0 approved.  
**Owner:** Ayush Raj  
**Target Repository:** `https://github.com/ayush13122/flexgrid-india`  
**Prior Reference (Read-Only):** `https://github.com/ayush13122/Solar-Forecasting`

---

## 1. Product Summary & Vision

**FlexGrid India** is an industry-oriented, deployable SaaS decision-support platform for **renewable energy integration, curtailment intelligence, battery energy storage system (BESS) optimization, and financial feasibility**. It empowers renewable energy developers, solar/wind plant operators, storage integrators, and energy planners in India to move from fragmented public reports and spreadsheet guesswork to auditable, physics-consistent decisions.

FlexGrid India combines:
1. Public regional Indian electricity and renewable generation datasets with verified provenance.
2. Historical weather/irradiance context (and future forecast interfaces when operational forecast feeds are connected).
3. Source-backed curtailment and ancillary dispatch (`TRAS-Down`) evidence preserved as distinct categories.
4. User-provided plant telemetry, export limits, and tariff/market inputs.
5. Chronologically validated machine learning models where labelled data supports them.
6. Deterministic BESS simulation, mathematical dispatch/sizing optimization, and transparent INR financial modeling.
7. A grounded AI assistant that explains outputs strictly by retrieving computed results, database records, and approved documentation.

> **Product Boundary:** FlexGrid India is a planning and analytical decision-support platform. It is **not** a live SCADA/EMS control system, utility real-time dispatch tool, bankable Independent Engineer certification, or guarantee of commercial returns.

---

## 2. Core Business Questions

Every product module, dataset, model, and API endpoint maps directly to one or more of the seven core business questions:

| # | Core Business Question | Primary Mode | Output Classification | Primary Module |
|---|---|---|---|---|
| **BQ-1** | What are the historical energy generation and demand trends? | Mode A (Grid Intelligence) | Measured / Aggregated | Regional Analytics & BI |
| **BQ-2** | When might renewable generation exceed available demand/flexibility under defined system constraints? | Mode A (Grid Intelligence) | Calculated / ML Estimate | Flexibility & Surplus Risk Engine |
| **BQ-3** | Where is renewable curtailment documented? | Mode A (Grid Intelligence) | Measured / Source-Reported | Curtailment & TRAS-Down Evidence Registry |
| **BQ-4** | How can battery storage help absorb or shift energy? | Mode B (Plant Feasibility) | Simulated | Deterministic BESS Simulator |
| **BQ-5** | What battery power rating (MW) and energy capacity (MWh) would be appropriate for a given scenario? | Mode B (Plant Feasibility) | Simulated / Optimized | BESS Sizing & Sensitivity Optimizer |
| **BQ-6** | What charging and discharging schedule is feasible? | Mode B (Plant Feasibility) | Simulated / Optimized | Dispatch Optimization Engine |
| **BQ-7** | What are the estimated investment, operational costs, revenue, savings, and payback period? | Mode B (Plant Feasibility) | Calculated (Assumption-Bound) | Financial Feasibility Calculator |

---

## 3. Epistemic Integrity: Four-Tier Output Classification

Every numerical metric, chart series, API response, export, and AI assistant answer in FlexGrid India **must** carry one of four explicit classifications:

1. **Measured (`measured`):** Directly reported in an audited source file or user plant telemetry (e.g., Grid-India hourly regional demand, CEA generation, user SCADA generation, documented curtailment table value).
2. **Calculated (`calculated`):** Deterministic arithmetic over measured or explicit input values (e.g., net load, capacity utilization factor, data completeness %, cash-flow NPV/IRR from explicit assumptions).
3. **ML Estimate (`estimated`):** Output of a statistical or machine learning model trained on historical data with documented chronological evaluation scope and error bounds (e.g., next-hour or day-ahead demand/generation forecast, or labelled flexibility risk where training labels exist).
4. **Simulated (`simulated`):** Output of a physical or techno-economic scenario model driven by user/configurable engineering and market assumptions (e.g., BESS SOC trajectory, shifted MWh, cycle degradation, revenue under tariff or market-price scenarios).

---

## 4. Target Users & Summary Personas

Detailed market context and persona pain points are documented in [Business and Customer Analysis](business-and-customer-analysis.md).

| Persona | Primary Role | Core Needs in FlexGrid India |
|---|---|---|
| **RE Project Developer / IPP** | Evaluates new solar, wind, or hybrid + BESS sites | Size co-located BESS (MW/MWh), quantify export-clipped energy recovery, test PPA/merchant tariff sensitivity |
| **Plant Operator / Asset Manager** | Manages operating solar/wind assets | Upload plant CSV telemetry, inspect generation anomalies, assess retrofit BESS dispatch feasibility |
| **BESS Integrator / Storage Analyst** | Designs storage bids (e.g., FDRE / Peak Power / RTC tenders) | Compare power-to-energy ratios (2h, 4h), degradation, cycle limits, round-trip efficiency losses, CAPEX/OPEX payback |
| **Energy Analyst / Grid Planner** | Studies state/regional RE integration & market trends | Track regional demand vs. VRE, inspect Grid-India VRE curtailment & TRAS-Down evidence separately, export to Power BI |
| **Demo / Portfolio Reviewer** | Evaluates engineering rigor across roles | Inspect reproducible pipelines, transparent provenance, unit-tested physics, and grounded AI Q&A |

---

## 5. Product Modes & Core User Journeys

### Mode A: Grid Intelligence (Regional & System Level)
Focuses on public regional electricity demand, solar/wind generation, weather context, documented curtailment evidence, and flexibility risk analysis. **Regional aggregates must never be presented as plant-level telemetry.**

- **Journey A1 — Regional Trend & Coverage Inspection:** Analyst selects an Indian grid region (or All-India aggregate where verified) and date range, views hourly/daily demand, solar, and wind time series with explicit units (`MW` / `MWh`), timezone (`UTC` / `IST`), source attribution, and missing-data indicators.
- **Journey A2 — Curtailment & TRAS-Down Evidence Audit:** Analyst inspects Grid-India Daily VRE report extractions. Total VRE curtailment records (if present in a given report) and `TRAS-Down` ancillary dispatch records are displayed in **separate panels/tables** with direct provenance links to the archived source PDF, internal report date, parser version, and extraction confidence/status.
- **Journey A3 — Configurable System Flexibility Screening:** Analyst runs a scenario-based net-load and thermal-flexibility screening calculation where coal/thermal minimum technical operating levels (e.g., configurable `40%`–`70%` or user-specified CERC/CEA unit parameters — **never hardcoded to 55%**) and ramp rates are exposed as inputs. Results are labelled `simulated` / `calculated` surplus risk, **never** "measured curtailment."
- **Journey A4 — Weather & Market Context Join:** Analyst overlays NASA POWER / ERA5 historical weather variables or user-authorized IEX RTM 15-minute price snapshots alongside generation/demand, with clear badges distinguishing historical reanalysis from operational forecasts.

### Mode B: Plant Feasibility (Asset & Scenario Level)
Focuses on plant-specific BESS sizing, dispatch scheduling, and financial viability.

- **Journey B1 — Scenario Creation & Validated Telemetry Upload:** Developer creates a plant scenario specifying location (lat/lon), technology (`Solar`, `Wind`, `Hybrid`), rated AC/DC capacity (`MW`/`MWp`), grid export limit (`MW`), and project horizon (years). Developer uploads a CSV/XLSX generation/load file, maps columns and units (`kW` vs `MW`, `kWh` vs `MWh`, timestamp timezone, interval minutes), and resolves schema/range validation errors before simulation.
- **Journey B2 — Illustrative Template Mode (When Plant Data Is Missing):** When a user lacks metered plant data, they may select an explicitly watermarked **Illustrative / Synthetic Scenario Template** (clearly labelled as non-measured assumptions, never real telemetry).
- **Journey B3 — BESS Sizing Sweep & Dispatch Optimization:** Developer configures candidate BESS ratings (`MW`, `MWh`), charge/discharge efficiencies, round-trip efficiency, SOC min/max bounds, max daily cycles, degradation model, and tariff/market price series. System runs deterministic simulation and mathematical optimization, returning feasible charge/discharge schedules, clipped/curtailed energy shifted, energy lost to RTE, cycle count, and capacity fade.
- **Journey B4 — Transparent Financial Comparison & Export:** Developer compares configurations side-by-side showing gross arbitrage/shifted-energy value separately from net cash flow (after CAPEX, fixed/variable OPEX, augmentation/replacement, taxes/discount rate), plus NPV, IRR, LCOS, and simple/discounted payback. Exports reproducible JSON/CSV/PDF summary with full assumption snapshot.

### Cross-Cutting Journey: Grounded AI Copilot
- **Journey C1 — Evidence-Backed Q&A:** User asks *"Why did the 50 MW / 200 MWh BESS yield higher net NPV than the 100 MWh option in Scenario S-14?"* or *"Which dates in October 2024 had missing Grid-India VRE PDFs?"* The copilot invokes allow-listed deterministic backend tools, cites exact `scenario_id`, `source_file_id`, assumptions, and units, and refuses to invent missing data or uncomputed metrics.

---

## 6. Functional Requirements Summary

Full numbered specifications and acceptance criteria are maintained in the [Software Requirements Specification (SRS)](SRS.md).

- **FR-01:** Source registry & immutable raw ingestion audit with SHA-256 checksums and idempotency.
- **FR-02:** Regional demand and renewable generation ingestion (Mendeley hourly dataset after workbook audit; CEA reports).
- **FR-03:** Historical weather/irradiance ingestion via NASA POWER Hourly API (`time-standard=UTC`) and ERA5 adapters.
- **FR-04:** Compliant market-price ingestion (user-uploaded IEX RTM 15-minute CSV exports or authorized feeds; no unauthorized scraping).
- **FR-05:** Automated monthly Grid-India Daily VRE PDF downloader, multi-layout table extractor, internal-date validator, and missing-report manifest.
- **FR-06:** Strict separation of documented VRE curtailment, `TRAS-Down` dispatch, and modelled flexibility/surplus risk.
- **FR-07:** Configurable data-quality validation engine (missingness, duplicates, negative/out-of-range checks, unit compatibility).
- **FR-08:** Regional analytical queries, SQL views, and Power BI-ready curated CSV/Parquet exports.
- **FR-09:** Plant scenario management and validated user telemetry CSV/XLSX upload workflow.
- **FR-10:** Deterministic BESS physics simulation engine (MW, MWh, SOC recurrence, efficiencies, degradation, cycle limits, export limits).
- **FR-11:** Mathematical BESS sizing & dispatch optimization (candidate `OR-Tools` benchmarked against `SciPy HiGHS` in M6, evaluated in optimization docs).
- **FR-12:** Transparent INR financial model exposing all assumptions and distinguishing gross arbitrage from net cash flow.
- **FR-13:** Chronologically validated ML forecasting & risk endpoints with model cards, baseline comparisons, and horizon labels.
- **FR-14:** Grounded AI copilot (Gemini API + RAG over docs/metadata + deterministic tool calling).
- **FR-15:** Multi-tenant authentication, RBAC, and organization-level data isolation prior to multi-user deployment.
- **FR-16:** Reproducible scenario comparison and audit-linked report exports.

---

## 7. Non-Functional Requirements Summary

Detailed measurable targets are specified in the [SRS.md](SRS.md#4-non-functional-requirements):
- **Scientific & Data Reproducibility:** Every derived dataset and simulation output links to exact `source_file_id`, `parser_version`, `transformation_version`, and immutable `scenario_input_snapshot_id`.
- **Time & Unit Rigor:** Store `UTC` timestamps alongside original timezone/timestamp and `interval_minutes`; store explicit units (`MW`, `MWh`, `INR/MWh`, `W/m^2`); never silently coerce incompatible units.
- **Security & Privacy:** Secrets in ignored `.env` / cloud secret manager; strict tenant isolation for uploaded plant telemetry; untrusted file hardening for PDFs/spreadsheets.
- **Performance & Reliability:** Idempotent retries with exponential backoff; async job queue for heavy PDF parsing, ML inference, and MILP optimization; sub-second interactive API reads for indexed regional series.
- **Testability & Observability:** Automated pytest, API contract, leakage, physics-invariant, and frontend tests; structured JSON logs with request/run correlation IDs.

---

## 8. Job-Role Engineering Evidence Matrix

Every component directly serves a real FlexGrid India product need while providing concrete, verifiable artifacts for the six target roles:

| Target Role | Concrete FlexGrid India Deliverables |
|---|---|
| **Data Engineer Intern** | Source-isolated ingestion adapters, Grid-India monthly PDF workflow, checksum manifest, internal-date validation, PostgreSQL time-series schema, Alembic migrations, ETL quality gates |
| **Data Analyst Intern** | Regional & plant EDA notebooks/reports, data-quality audit summaries, documented SQL KPI views, Power BI semantic model over curated exports/views |
| **Machine Learning Intern** | Chronological train/val/test splits, leakage tests, persistence & seasonal baselines, LightGBM/XGBoost/Scikit-learn demand & generation models, residual/error analysis, model cards |
| **Backend Developer Intern** | FastAPI modular monolith (`/api/v1`), Pydantic unit/schema validation, SQLAlchemy/PostgreSQL persistence, async worker tasks, auth/RBAC, OpenAPI spec, Pytest API suite |
| **Full-Stack Developer Intern** | Next.js + TypeScript + Tailwind SaaS workspace (Mode A & Mode B), CSV upload/column-mapping wizard, interactive BESS & financial comparison charts, provenance badges, Playwright/RTL tests |
| **AI Engineer Intern** | Gemini API integration, RAG index over FlexGrid engineering docs & source metadata, strict allow-listed tool calling to backend calculators, citation & refusal evaluation suite |

---

## 9. MVP Scope Boundaries

### Included in MVP (Milestones M1–M9)
- Audited ingestion of Grid-India Daily VRE reports, Mendeley regional hourly data (post-audit), CEA cross-checks, NASA POWER UTC weather, and user-uploaded IEX CSV / plant CSV files.
- Mode A Grid Intelligence explorer with explicit coverage, missingness, and curtailment vs. `TRAS-Down` separation.
- Mode B Plant Feasibility simulator, LP/MILP BESS dispatch & sizing comparison, and transparent INR cash-flow analysis.
- Chronologically validated ML baselines/models where labelled training data exists.
- Grounded Gemini AI copilot querying real app calculations and approved documentation.
- Power BI exports/views, Dockerized deployment, GitHub Actions CI, and comprehensive test suites.

### Explicitly Excluded from MVP
- Live SCADA/telemetry streaming or hardware RTU integration.
- Automated real-time bidding or physical dispatch control of grid/battery assets.
- Nationwide plant-level curtailment maps inferred from regional aggregates.
- Unverified scraping of copyright-protected market feeds or bypassing portal auth/CAPTCHAs.
- Guarantees of bankability, PPA revenue, or commercial investment returns.

---

## 10. Milestone 0 & Overall Success Criteria

1. All 6 candidate sources + ERA5 audited with documented access, coverage, formats, units, terms, and blockers.
2. Conceptual and physical data model prevents conflating measured curtailment, `TRAS-Down`, surplus risk, and simulations.
3. BESS simulator mathematically enforces energy balance, SOC bounds, RTE boundary, cycle limits, and degradation.
4. ML pipelines enforce chronological splits and baseline comparison without target leakage.
5. Financial outputs are 100% reproducible from displayed scenario assumptions.
6. End-to-end documentation links, diagrams, and architecture decisions are consistent and reviewed prior to M1.

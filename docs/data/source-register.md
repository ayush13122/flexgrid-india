# Data Source Register — FlexGrid India

**Status:** Milestone 0 Baseline (Public metadata & accessibility probed on 2026-12-04; file-level & workbook inspection scheduled for Milestone 1).  
**Related:** [Dataset Availability & Limitations Report](dataset-availability-and-limitations.md) | [Ingestion & ETL Architecture](ingestion-and-etl-architecture.md) | [Data Dictionary](data-dictionary.md)

> **Governance Rule:** A URL is not proof of completeness, data quality, or reuse rights. Never assume coverage from a dataset title alone. Every ingested dataset must retain `source_id`, `source_url`, `retrieved_at_utc`, `source_report_date`, `coverage_start`, `coverage_end`, `timestamp_timezone`, `spatial_granularity`, `temporal_granularity`, `unit`, `licence_or_terms`, `file_checksum`, `parser_version`, `quality_status`, and `transformation_version`.

---

## 1. Verified & Candidate Source Registry

| Source ID | Source Name & Publisher | Official URL | M0 Accessibility Status | Expected Content & Format | Expected Spatial / Temporal Granularity | Licence / Terms Status | Primary FlexGrid Use | M1 Verification Required |
|---|---|---|---|---|---|---|---|---|
| `SRC-GRIDINDIA-VRE` | **Grid-India Daily VRE Reports** (Grid Controller of India Ltd. / NLDC) | `https://grid-india.in/en/reports/daily-vre-report` | HTTP 200 returns client-side SPA shell (8.8 KB); PDF links rendered dynamically by JS | Daily PDF reports covering VRE generation, curtailment tables (where reported), and `TRAS-Down` dispatch | Regional / All-India (report-dependent); Daily PDFs | Public government/system operator portal; verify specific terms & attribution notice on portal/PDFs in M1 | Source-backed curtailment & `TRAS-Down` evidence (kept strictly separate) | Inspect rendered SPA portal, monthly archive navigation, sample PDFs across multiple months, internal report dates, table schema drift, and units |
| `SRC-MENDELEY-RE` | **Mendeley Hourly Indian Electricity Dataset (`y58jknpgs8/2`)** (IIT Guwahati & NERLDC / Grid-India) | `https://data.mendeley.com/datasets/y58jknpgs8/2` (DOI: `10.17632/y58jknpgs8.2`) | Metadata API HTTP 200; public `/files` API returned `400` / `[]` (`data_licence` returned `null`) | PMU-based electricity demand, solar, and wind generation across five combined regional grid networks | Five Indian regional grids (NR, WR, SR, ER, NER); claimed 1-hour interval | **Unverified (`null` in public API)** — must inspect dataset webpage & downloaded files in M1 | Historical regional demand, solar & wind analytics and chronological ML baselines | Reconcile title (*Sep 2021–Jun 2025*) vs. description (*Sep 2021–Dec 2023*); inspect actual Excel/CSV workbooks, exact columns, timezone (`IST` vs `UTC`), units (`MW` vs `MWh`), missingness, and licence |
| `SRC-CEA-GEN` | **Central Electricity Authority (CEA)** (Ministry of Power, GoI) | `https://cea.nic.in/` (`daily-renewable?lang=en`, `gen-re.cea.gov.in`) | Home HTTP 200; `/renewable-generation/?lang=en` returned 404; daily RE links route to `/reports/external/daily-renewable?lang=en` & `gen-re.cea.gov.in` | State-wise and source-wise renewable generation (solar, wind, biomass, small hydro, etc.) & conventional generation | State / All-India; Daily & Monthly reports (PDF/portal tables) | Public Government of India data; verify portal terms & attribution in M1 | Cross-checks of state/regional renewable trends & installed capacity context | Verify exact accessible report endpoints, report revision rules, units (`MU` = million units = `GWh`), and date coverage |
| `SRC-NASA-POWER` | **NASA POWER Hourly API** (NASA Langley Research Center) | `https://power.larc.nasa.gov/docs/services/api/temporal/hourly/` | Docs HTTP 200; REST API documented & publicly accessible | Satellite-derived solar irradiance & meteorological Analysis Ready Data (ARD) | Single point or regional grid; 1-hour interval (`2001-01-01` to Near Real Time) | Open NASA data with required citation/acknowledgment | Historical weather/solar covariates for regional & plant EDA and ML | Confirm `RE` community parameter list, verify `time-standard=UTC` enforcement (API defaults to `LST`), and document spatial resolution |
| `SRC-ERA5` | **Copernicus ERA5 Reanalysis** (ECMWF / Copernicus C3S) | `https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels` | Referenced from `Solar-Forecasting`; live CDS API access requires registered CDS key | Hourly atmospheric & cloud-cover reanalysis (high/mid/low cloud, wind gusts, 900 hPa / surface variables) | Approx. 0.25-degree grid; 1-hour interval | Copernicus C3S Licence (attribution required; API token needed) | Optional/secondary atmospheric weather context for plant/regional studies | Verify CDS account/terms if ERA5 variables beyond NASA POWER are required in M1/M5 |
| `SRC-IEX-RTM` | **Indian Energy Exchange (IEX) RTM Market Snapshot** | `https://www.iexindia.com/market-data/real-time-market/market-snapshot` | HTTP 200 server-rendered HTML table (from `2022-04-01` onward) | 15-minute block RTM bids, `MCV (MW)`, `Final Scheduled Volume (MW)`, `MCP (Rs/MWh)` | All-India / market clearing; 15-min blocks (96/day, 48 sessions) | **"All rights reserved. Only correct quotation with attribution is permitted."** | Arbitrage & market price scenarios in Mode B (and market context in Mode A) | **No unauthorized bulk scraping.** Use user-exported IEX CSV uploads or illustrative tariff scenarios unless formal permission/API access is obtained |
| `SRC-NREL-SAM` | **NREL System Advisor Model (SAM / PySAM)** | `https://sam.nlr.gov/battery-storage.html` | HTTP 200; open-source desktop & `PySAM` Python package | Techno-economic BESS simulation methodology (AC/DC coupling, SOC, degradation, replacement, cash flows) | Simulation methodology & reference model (configurable interval) | Open-source BSD-style NREL licence (verify exact PySAM/SAM repo licence) | Engineering physics benchmark & validation reference for FlexGrid BESS simulator | Confirm parameter alignment (`AC`/`DC` boundary, cycle & calendar aging) while keeping India-specific INR tariffs/taxes separate |
| `SRC-USER-PLANT` | **User Plant Telemetry & Scenario Inputs** (Customer / Developer) | Uploaded via Mode B UI/API | N/A (tenant-scoped upload) | Plant generation (`MW`/`kW`), export, schedule, availability, curtailment instructions, feeder cap | Plant-specific; 15-min or 1-hour interval | Private tenant-owned; strict isolation & retention policy | Mode B plant feasibility, BESS sizing, and dispatch simulation | Define canonical CSV/XLSX validation templates and metering boundary rules (M3/M6) |
| `SRC-BESS-VENDOR` | **BESS Vendor & Project Financial Inputs** | Entered per `PlantScenario` or dated preset | N/A (scenario configuration) | CAPEX (`INR/kWh`, `INR/kW`), OPEX, charge/discharge eff., RTE, C-rate, SOC limits, cycle warranty, degradation | Project-specific scenario metadata | User-configured or dated public benchmark (must cite source & year) | BESS sizing, degradation, and INR cash-flow calculations | Document dated reference ranges and sensitivity bounds (M6) |

---

## 2. Semantic Separation Rules (Non-Negotiable)

FlexGrid India strictly separates the following six energy concepts across database tables, API schemas, UI charts, Power BI views, and AI copilot answers:

1. **Measured Renewable Generation:** Metered or officially reported solar/wind energy output (`MWh` or `MW`).
2. **Scheduled Generation:** Forecasted/declared schedule submitted to SLDC/RLDC/NLDC.
3. **Documented Renewable Curtailment:** Curtailment explicitly reported in verifiable source tables (e.g., Grid-India Daily VRE report) with documented measurement/counterfactual boundary.
4. **TRAS-Down Ancillary Dispatch:** Tertiary Reserve Ancillary Service downward dispatch evidence (`TRAS-Down`). It is a grid-balancing mechanism and **must never be equated with all renewable curtailment**.
5. **Modelled Potential Surplus / Flexibility Risk:** Deterministic calculation or ML estimate of when VRE may exceed net demand plus configurable thermal/grid flexibility. It is **not** measured curtailment.
6. **Simulated Battery-Shifted Energy:** Energy absorbed and discharged by a simulated BESS under explicit MW, MWh, efficiency, SOC, cycle, degradation, and export constraints.

---

## 3. Mandatory Provenance Metadata Contract

Every ingested file or API pull must populate the following fields in `data_source`, `ingestion_run`, and `source_file`:

```text
source_id, source_url, retrieved_at_utc, source_report_date,
coverage_start_utc, coverage_end_utc, source_timezone,
spatial_granularity, temporal_granularity_minutes, original_unit,
canonical_unit, licence_or_terms, file_checksum_sha256,
parser_version, quality_status, transformation_version
```

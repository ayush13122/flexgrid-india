# Dataset Availability & Limitations Report — FlexGrid India (M0)

**Status:** Milestone 0 Audit Baseline (Probed 2026-12-04; deep file/workbook inspection in Milestone 1)  
**Parent Document:** [Data Source Register](source-register.md)

---

## 1. Purpose & Methodology

Per FlexGrid India engineering rules, Milestone 0 prohibits assuming dataset coverage, schemas, units, or reuse rights from a webpage title or secondary blog post. During M0, lightweight read-only HTTP and metadata probes were executed against the six candidate URLs (A–F) without downloading bulk datasets, bypassing access controls, or scraping protected feeds. This report documents **verified M0 observations**, **identified discrepancies/blockers**, and **exact M1 verification actions**.

---

## 2. Source-by-Source Findings & Limitations

### A. Grid-India Daily VRE Reports
- **URL Checked:** `https://grid-india.in/en/reports/daily-vre-report`
- **M0 Observed Behavior:**
  - HTTP `200 OK`, `Content-Type: text/html; charset=utf-8`, response size `8,813` bytes.
  - HTML is a client-side Single-Page Application (SPA) shell referencing `/assets/index-CO5t6Yxl.js`. Static HTML inspection yields zero direct `.pdf` links.
- **Confirmed Limitations & Risks:**
  - Simple HTTP GET scraping of the HTML page cannot discover PDF URLs; M1 must inspect the rendered page in a browser or examine documented public portal listings to understand how daily PDFs are indexed by month/year.
  - Reports are individual daily PDFs whose table layouts, column headers, units (`MU` vs `MW` vs `GWh`), and regional breakdowns may evolve over time.
  - Filename dates and portal listing dates can differ from the **internal report date printed inside the PDF**.
  - Not all daily VRE reports necessarily include identical curtailment or `TRAS-Down` tables.
- **M1 Verification Plan:** Render the public portal page, retrieve a small stratified sample of daily PDFs (e.g., 2–3 dates across different years/months), document exact table structures, verify internal report dates, and design the monthly downloader + multi-layout parser specification.

---

### B. Mendeley Hourly Indian Electricity Dataset (`y58jknpgs8/2`)
- **URL Checked:** `https://data.mendeley.com/datasets/y58jknpgs8/2` and public metadata endpoint `https://data.mendeley.com/public-api/datasets/y58jknpgs8?version=2`
- **M0 Observed Behavior:**
  - Metadata API returned HTTP `200 OK` (DOI `10.17632/y58jknpgs8.2`, published `2025-09-15T18:07:44.333Z`, contributors from IIT Guwahati & NERLDC / Grid-India).
  - **CRITICAL DISCREPANCY DETECTED:**
    - Dataset **Title**: *"Electricity Demand, Solar and Wind Generation Data (**September 2021- June 2025**) of India at 1-hour interval"*
    - Dataset **Description**: *"...consists of PMU-electricity demand, solar and wind generation data of all the combined five regional grid networks of India at the 1-hour interval between the period of **September 2021 to December 2023**"*
  - **Missing Public Metadata:** `data_licence` / `license` returned `null` in the JSON metadata, `files` in metadata returned `[]`, and `/public-api/datasets/y58jknpgs8/files?version=2` returned `{"error":400}`.
- **Confirmed Limitations & Risks:**
  - Cannot confirm whether actual files span Dec 2023 or Jun 2025 without downloading and inspecting the workbook(s).
  - Cannot confirm whether data is *All-India combined* or *broken out by each of the five regions* (NR, WR, SR, ER, NER), nor whether values are instantaneous hourly `MW` or hourly energy `MWh`, nor whether timestamps are `IST (UTC+05:30)` or `UTC`.
  - Licence/attribution terms must be verified from the rendered Mendeley webpage or included README before commercial/public redistribution.
- **M1 Verification Plan:** Download the dataset files via the browser/official download link in M1 (outside Git), inspect all sheets/columns/date ranges/units/missingness, reconcile the 2023 vs. 2025 coverage discrepancy, and verify the exact licence.

---

### C. Central Electricity Authority (CEA)
- **URL Checked:** `https://cea.nic.in/` and `https://cea.nic.in/renewable-generation/?lang=en`
- **M0 Observed Behavior:**
  - Main portal `https://cea.nic.in/` returned HTTP `200 OK`.
  - Candidate path `https://cea.nic.in/renewable-generation/?lang=en` returned **HTTP 404**.
  - Observed active navigation links on `cea.nic.in`:
    - `/reports/external/daily-generation?lang=en`
    - `/reports/external/daily-renewable?lang=en` (routes to CEA RE portal `gen-re.cea.gov.in`)
    - `/reports/dashboardView?...title=Renewable%20Generation&lang=en`
- **Confirmed Limitations & Risks:**
  - CEA reports span daily, monthly, and dashboard views with differing reporting lags, revisions (provisional vs. final), and energy units (typically Million Units `MU` = `GWh` rather than hourly `MW`).
  - State/source-wise aggregates cannot be downscaled to individual plants or hourly dispatch profiles.
- **M1 Verification Plan:** Inspect `/reports/external/daily-renewable?lang=en` (`gen-re.cea.gov.in`) and monthly RE PDF/Excel downloads to document exact file formats, units, revision policies, and coverage.

---

### D. NASA POWER Hourly API
- **URL Checked:** `https://power.larc.nasa.gov/docs/services/api/temporal/hourly/`
- **M0 Observed Behavior:**
  - Documentation returned HTTP `200 OK`.
  - Verified specifications from official docs:
    - Hourly UTC and LST archives available from **`2001/01/01` to Near Real Time (NRT)**.
    - Supports `JSON`, `CSV`, `NetCDF`, `XARRAY`, `ASCII`, `SAM`, `SRW`, and `EPW` (`EPW` is SB-community only, starting `2000/01/01`).
    - **CRITICAL TIMEZONE FINDING:** The Hourly API **defaults to `time-standard=LST`** (Local Solar Time computed on 15-degree longitude swaths, which **does not match IST `UTC+05:30`**!). Calling without `time-standard=UTC` would introduce a 30-minute or longitude-dependent timezone error across India.
    - **API Request Cap:** Maximum of **15 parameters per request**.
    - **Spatial Resolution:** Single-point or regional grid averages at native satellite/MERRA-2 grid resolution; wind elevation customization (`10m`–`300m`) is available only under `Point`.
- **Confirmed Limitations & Risks:**
  - NASA POWER provides **historical satellite/reanalysis observations**, **not** operational future weather forecasts (consistent with lessons from `Solar-Forecasting`).
  - Point-vs-grid mismatch: coarse spatial grid values do not capture micro-climate or local cloud-transient effects at a specific inverter block.
- **M1 Verification Plan:** Test a small single-point `UTC` JSON request for one Indian coordinate (`time-standard=UTC`, `community=RE`, <=15 parameters) to verify response schema, fill values (`-999`), and exact parameter units (`W/m^2` vs `MJ/m^2/hr` vs `kWh/m^2/day`).

---

### E. Indian Energy Exchange (IEX) — Real-Time Market (RTM) Snapshot
- **URL Checked:** `https://www.iexindia.com/market-data/real-time-market/market-snapshot`
- **M0 Observed Behavior:**
  - Returned HTTP `200 OK` with server-rendered HTML market table.
  - Verified from page text: 15-minute time-block RTM data is available from **1st April 2022 onwards**.
  - Observed table headers: `Date`, `Hour`, `Session ID`, `Time Block` (e.g., `00:00-00:15`), `Purchase Bid (MW)`, `Sell Bid (MW)`, `MCV (MW)`, `Final Scheduled Volume (MW)`, `MCP (Rs/MWh)`.
  - **CRITICAL LICENCE / TERMS BLOCKER:** Page disclaimer explicitly states: *"The above information is a publication of IEX. All rights reserved. Only correct quotation with attribution is permitted."*
- **Confirmed Limitations & Risks:**
  - Automated bulk scraping or redistribution of IEX market pages violates *"All rights reserved"* terms unless explicit written permission or an authorized member/data API licence is obtained.
  - Historical RTM clearing prices reflect past liquidity/congestion and do not guarantee future merchant arbitrage spreads; real market participation also incurs transmission/scheduling/exchange charges.
- **M1 Verification Plan & Approved M0 Policy:** Per user decision #1, **do not perform automated bulk scraping**. Build the canonical IEX 15-minute CSV parser around **user-exported CSV uploads** (with explicit IEX attribution metadata) and configurable tariff/price scenarios, while documenting an authorized API/feed adapter interface for future licensed integration.

---

### F. NREL System Advisor Model (SAM / PySAM)
- **URL Checked:** `https://sam.nlr.gov/battery-storage.html`
- **M0 Observed Behavior:**
  - Returned HTTP `200 OK`.
  - Verified capabilities: standalone FTM and hybrid PV+BESS, AC/DC coupling, automatic and manual dispatch, SOC/voltage/temperature-dependent degradation, battery replacement modeling, and `PySAM` Python bindings + open-source repositories.
- **Confirmed Limitations & Risks:**
  - Built-in financial templates in SAM are US-centric (federal ITC, MACRS depreciation, USD utility tariffs) and do **not** natively represent Indian CERC/SERC tariff orders, GST, INR discounting, or Indian grid deviation (DSM) rules.
- **M1/M6 Plan:** Use NREL SAM / `PySAM` physics and degradation formulations as an engineering reference and cross-check benchmark, while implementing FlexGrid's financial calculator natively for transparent INR scenario modeling.

---

## 3. Summary Matrix of Blockers & Unverified Items Entering M1

| Item | Severity | Nature of Gap / Blocker | Required Action in M1 |
|---|---|---|---|
| **Mendeley Date Discrepancy & Licence** | High | Title says `Sep 2021–Jun 2025`; description says `Sep 2021–Dec 2023`; `license` field `null` in API | Download & audit actual workbook(s); verify webpage licence & actual max timestamp |
| **Grid-India SPA & PDF Schema Variance** | High | Portal HTML is JS-rendered; individual daily PDFs may vary in table structure/units | Inspect portal & sample PDFs across multiple months/years; build multi-layout fixture set |
| **IEX Copyright Restrictions** | High | *"All rights reserved"* prohibits unauthorized scraping/redistribution | Support user-uploaded CSV exports + tariff presets; obtain written permission before any automated feed |
| **CEA URL Structure & Revision Cadence** | Medium | `/renewable-generation/?lang=en` is 404; active reports live under `/reports/external/daily-renewable` & `gen-re.cea.gov.in` | Audit active CEA daily/monthly report files, `MU` units, and revision notes |
| **NASA POWER `LST` Default** | Medium | API defaults to `LST` instead of `UTC` | Enforce `time-standard=UTC` in adapter config & unit tests |
| **ERA5 Credentials & Download Latency** | Low/Medium | Requires Copernicus CDS account/API key and queue latency | Use NASA POWER as primary M1–M3 weather source; add ERA5 adapter optionally if cloud-cover/900 hPa features are needed |

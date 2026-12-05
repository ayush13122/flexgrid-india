# Data Ingestion & ETL Architecture — FlexGrid India

**Status:** Milestone 0 Design Specification (Implementation starts M1–M2)  
**Related:** [Source Register](source-register.md) | [Dataset Limitations](dataset-availability-and-limitations.md) | [Database Schema](../architecture/database-schema.md)

---

## 1. ETL Architectural Principles

1. **Bronze / Silver / Gold Separation:**
   - **Raw / Bronze (`data/raw/` or S3):** Exact original bytes (PDFs, Excel workbooks, JSON responses, uploaded CSVs) stored immutably with SHA-256 checksums and ingestion metadata.
   - **Interim / Silver (`data/interim/` + staging):** Parsed, typed intermediate tables retaining original column names, original timestamps, and `quality_flag` annotations before deduplication/imputation decisions.
   - **Canonical / Gold (PostgreSQL + `data/processed/` BI exports):** Normalized UTC time series, explicit units, and tenant-scoped records.
2. **Adapter Isolation:** Each external source has an isolated adapter module (`src/ingestion/adapters/<source>/`) returning a standardized `RawArtifactManifest` + parsed records, completely decoupled from downstream analytics/ML/optimization.
3. **Reliability Controls:** Every network adapter implements configurable request timeouts, exponential-backoff retries (`tenacity` on HTTP 429/5xx), polite rate limiting, checksum-based idempotency, and structured ingestion run logs (`ingestion_run`).

---

## 2. ETL Pipeline Flow Diagram

```mermaid
flowchart LR
  subgraph Extract["1. Source Adapters (Isolated)"]
    A1["Grid-India Monthly PDF Worker"]
    A2["NASA POWER UTC Client"]
    A3["Mendeley / CEA File Loader"]
    A4["User CSV/XLSX Uploader (Plant & IEX)"]
  end

  subgraph Landing["2. Immutable Raw Landing"]
    CHK["SHA-256 Checksum & Idempotency Check"]
    RAW["Raw Artifact Store (data/raw / Object Store)"]
    MAN["source_file & Missing-Report Manifest"]
  end

  subgraph Transform["3. Parse & Quality Gate"]
    PRS["Versioned Parser (parser_version)"]
    DT["Internal-Date & Timezone (UTC) Validator"]
    QA["Unit, Range, Duplicate & Gap Auditor"]
  end

  subgraph Load["4. Canonical Persistence & BI"]
    PG[("PostgreSQL Curated Tables")]
    ISS["data_quality_issue Log"]
    BI["Curated Parquet / CSV BI Exports"]
  end

  A1 --> CHK
  A2 --> CHK
  A3 --> CHK
  A4 --> CHK
  CHK -->|New checksum| RAW --> PRS
  CHK -->|Duplicate checksum| MAN
  A1 -->|Missing day| MAN
  PRS --> DT --> QA
  QA -->|Valid / Flagged| PG
  QA -->|Anomalies| ISS
  PG --> BI
```

---

## 3. Source-Specific Workflows

### 3.1 Grid-India Daily VRE Reports (Automated Monthly Download & PDF Extraction)
*Design constraint from M0 probe:* `https://grid-india.in/en/reports/daily-vre-report` serves a client-side SPA shell (`/assets/index-CO5t6Yxl.js`), and daily PDFs may differ in table structure or have filename vs. internal-date mismatches.

1. **Monthly Discovery & Download (M1–M2 verification required):**
   - Scheduled monthly job runs for target `(year, month)` (e.g., on the 3rd of the following month plus backfill catch-up).
   - Queries only officially public portal endpoints discovered during M1 browser audit (never bypassing auth/CAPTCHAs).
   - Iterates expected calendar days `1..N` of the month:
     - If a daily PDF is absent on the portal, logs a `manifest_status = 'missing_upstream'` entry (`file_checksum_sha256 = NULL`) in `source_file` for that `report_date_portal` (enforced idempotently via `uq_source_file_missing_current`). **Never fabricates a daily record or fake checksum.**
     - Downloads available PDFs with rate limiting (e.g., <=1 req/sec), verifies `%PDF-` magic bytes and size bounds, recomputes lowercase 64-char hex `file_checksum_sha256` directly from the downloaded raw file bytes, and checks `(data_source_id, logical_key, scope_key, file_checksum_sha256)` across all prior `ingestion_run`s:
       - If an identical file-bearing record already exists (`uq_source_file_checksum_present`), reuses `source_file_id` idempotently.
       - If the `logical_key` previously had `manifest_status = 'missing_upstream'`, transitions that prior manifest row to `manifest_status = 'missing_upstream_superseded'` (keeping `file_checksum_sha256 = NULL`) and inserts the new `downloaded` row pointing `supersedes_source_file_id` to it.
       - If an earlier file-bearing record is revised with a new checksum, transitions the old file-bearing row to `manifest_status = 'superseded'` (retaining its actual `file_checksum_sha256`) and inserts the new row linked via `supersedes_source_file_id` (enforced by non-null `scope_key` composite self-FK).
2. **Multi-Layout PDF Extraction Pipeline:**
   - **Step A — Internal Date Validation:** Extract header text on page 1 via `pdfplumber`/`pymupdf` regex to parse `report_date_internal`. If `report_date_internal != report_date_portal`, set `date_mismatch_flag = TRUE`, log a `data_quality_issue`, and key curated records by **`report_date_internal`** (after validation) rather than blindly trusting the filename.
   - **Step B — Layout Fingerprinting & Registry:** Match extracted table headers against versioned layout definitions (`v1`, `v2`, etc.). If an unrecognized table structure appears, mark `manifest_status = 'quarantined'` and alert for parser extension rather than silently misparsing columns.
   - **Step C — Category Routing:** Route explicit curtailment tables to `curtailment_evidence` and `TRAS-Down` tables to `tras_down_record`, preserving `original_value`, `original_unit` (e.g., `MU`), `table_label`, and `parser_version`.

### 3.2 NASA POWER Hourly UTC Adapter
1. Accepts target `(lat, lon)` or regional representative coordinates, `start_date`, `end_date`, and parameter list.
2. **Enforces `time-standard=UTC`** on every request (overriding NASA POWER's `LST` default).
3. Chunks parameter lists into batches of **<= 15 parameters** per API call and caches raw JSON responses by `(lat, lon, date_range, param_hash)`.
4. Converts NASA fill values (`-999`) to `NULL` with `quality_flag = 'missing'`, records `is_reanalysis = TRUE`, and stores exact NASA units.

### 3.3 Mendeley Hourly Dataset & CEA Reports
- **Mendeley:** Manual/scripted download of verified v2 workbook(s) in M1; workbook parser validates sheet names, resolves the Sep 2021–Dec 2023 vs. Jun 2025 coverage discrepancy, converts declared timezone (`IST` -> `UTC`) while keeping `original_timestamp_raw`, and rejects silent zero-filling of missing hours.
- **CEA:** Monthly/daily adapter targets verified public links (`/reports/external/daily-renewable?lang=en`, `gen-re.cea.gov.in`) documented in M1, storing `MU` (`GWh`) explicitly and recording provisional vs. revised report tags.

### 3.4 User-Uploaded Plant Telemetry & IEX RTM CSVs
1. User uploads `.csv` or `.xlsx` via `POST /api/v1/scenarios/{id}/uploads` (size cap e.g. 25 MB, extension + MIME + UTF-8/encoding checks).
2. User declares column mapping (`timestamp_col`, `generation_col`, `unit` [`kW`/`MW`/`kWh`/`MWh`], `timezone` [`Asia/Kolkata`/`UTC`], `interval_minutes` [`15`/`60`]).
3. For IEX RTM CSV exports, parser validates the 96-block/day structure (`00:00-00:15`..`23:45-24:00`), `MCP (Rs/MWh)` numeric bounds, and attaches required IEX attribution metadata.
4. Quarantine-first staging: if validation fails (`>0` unparseable timestamps or mixed units), return line-numbered `422` diagnostics without partial writes.

---

## 4. Data Quality Gate Rules (`QA` Engine)

Inspired by the audit pipeline in `ayush13122/Solar-Forecasting`:
- **Temporal checks:** Duplicate timestamp detection, monotonic ordering, gap enumeration (count and longest contiguous missing run).
- **Physical checks:** Irradiance bounds (`0 <= GHI <= 1400 W/m^2`), negative generation audit (flag small nighttime inverter draw vs. large implausible negatives), SOC/power bounds.
- **Granularity & Unit checks:** Reject mixing `MW` and `MWh` in the same metric series; enforce strict XOR scope (`(region_id IS NOT NULL AND plant_id IS NULL)` for regional/national series vs. `(plant_id IS NOT NULL AND region_id IS NULL)` for plant telemetry).
- **Audit Output:** Generate a machine-readable JSON + Markdown quality summary per ingestion run before promoting records to analytics/ML/BI.

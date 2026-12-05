# Initial Data Model & Entity Relationship Diagram — FlexGrid India

**Status:** M0 approved; conceptual model independently reviewed. Physical schema implementation remains scheduled for the applicable implementation milestones ([Database Schema](database-schema.md)).  
**Related:** [Database Schema](database-schema.md) | [Data Dictionary](../data/data-dictionary.md) | [Source Register](../data/source-register.md)

---

## 1. Conceptual Entity Relationship Diagram (24 Domain Entities)

```mermaid
erDiagram
  ORGANIZATION ||--o{ MEMBERSHIP : has
  USER ||--o{ MEMBERSHIP : belongs_to
  ORGANIZATION ||--o{ PLANT : owns
  ORGANIZATION ||--o{ PLANT_SCENARIO : owns
  ORGANIZATION ||--o{ SCENARIO_INPUT_SNAPSHOT : owns
  ORGANIZATION ||--o{ BACKGROUND_JOB : scopes
  ORGANIZATION ||--o{ REPORT : owns
  ORGANIZATION ||--o{ SOURCE_FILE : uploads

  DATA_SOURCE ||--o{ INGESTION_RUN : executes
  DATA_SOURCE ||--o{ SOURCE_FILE : identifies
  INGESTION_RUN ||--o{ SOURCE_FILE : retrieves
  SOURCE_FILE ||--o{ DATA_QUALITY_ISSUE : logs

  REGION ||--o{ ENERGY_OBSERVATION : scopes_xor
  PLANT ||--o{ ENERGY_OBSERVATION : measures_xor
  SOURCE_FILE ||--o{ ENERGY_OBSERVATION : backs

  REGION ||--o{ WEATHER_OBSERVATION : covers_xor
  PLANT ||--o{ WEATHER_OBSERVATION : locates_xor
  SOURCE_FILE ||--o{ WEATHER_OBSERVATION : backs

  REGION ||--o{ MARKET_PRICE_OBSERVATION : applies_to
  SOURCE_FILE ||--o{ MARKET_PRICE_OBSERVATION : backs

  REGION ||--o{ CURTAILMENT_EVIDENCE : reports
  SOURCE_FILE ||--o{ CURTAILMENT_EVIDENCE : evidences

  REGION ||--o{ TRAS_DOWN_RECORD : reports
  SOURCE_FILE ||--o{ TRAS_DOWN_RECORD : evidences

  REGION ||--o{ FORECAST_RUN : forecasts_xor
  PLANT ||--o{ FORECAST_RUN : forecasts_xor
  FORECAST_RUN ||--o{ FORECAST_PREDICTION : produces

  PLANT ||--o{ PLANT_SCENARIO : configures
  PLANT_SCENARIO ||--o{ FINANCIAL_ASSUMPTION : defines
  PLANT_SCENARIO ||--o{ SCENARIO_INPUT_SNAPSHOT : freezes
  SCENARIO_INPUT_SNAPSHOT ||--o{ BATTERY_CONFIGURATION : evaluates
  BATTERY_CONFIGURATION ||--o{ DISPATCH_INTERVAL : simulates
  SCENARIO_INPUT_SNAPSHOT ||--o{ FINANCIAL_RESULT : binds
  BATTERY_CONFIGURATION ||--o{ FINANCIAL_RESULT : yields
  PLANT_SCENARIO ||--o{ REPORT : summarizes
  SCENARIO_INPUT_SNAPSHOT ||--o{ REPORT : pins
```

---

## 2. Core Data Modelling Rules

1. **Full Provenance Chain & Source-Aware Idempotency:** Every curated observation (`energy_observation`, `weather_observation`, `market_price_observation`, `curtailment_evidence`, `tras_down_record`) references `source_file_id`. `source_file` derives a non-null `scope_key` (`'public'` or `'org:<uuid>'`), enforces run-to-source consistency via composite FK `(ingestion_run_id, data_source_id)`, enforces cross-run idempotency via `(data_source_id, logical_key, scope_key, file_checksum_sha256)`, and constrains `supersedes_source_file_id` via non-null composite self-FK `(supersedes_source_file_id, data_source_id, logical_key, scope_key)` so both public and tenant files are protected at the DB level.
2. **Strict Separation of Evidence Categories:**
   - `curtailment_evidence` stores only explicitly reported curtailment rows from verified reports (e.g., Grid-India Daily VRE reports).
   - `tras_down_record` stores only `TRAS-Down` ancillary dispatch records—never merged into `curtailment_evidence`.
   - Modelled flexibility/surplus risk is stored in `forecast_run` / `forecast_prediction` / scenario outputs with `output_classification = 'estimated' | 'simulated'`, never in `curtailment_evidence`.
3. **Strict Mutual-Exclusion (XOR) Scope for Observations & Forecasts:**
   - Every row in `energy_observation`, `weather_observation`, and `forecast_run` belongs to **exactly one** spatial scope:
     - **Regional (or National) Observation:** `region_id IS NOT NULL AND plant_id IS NULL`.
     - **Plant Observation:** `plant_id IS NOT NULL AND region_id IS NULL`.
   - **National-Level Representation:** All-India (`national`) series are represented by a `region` record with `granularity = 'national'` (e.g., `region_code = 'IND'`, `parent_region_id = NULL`), while regional grids (`NR`, `WR`, `SR`, `ER`, `NER`) reference it via `parent_region_id`. This keeps regional and national observations uniform under the exact same `region_id IS NOT NULL AND plant_id IS NULL` constraint.
4. **Time & Interval Fidelity:** Every time-series row stores `interval_start_utc` (`timestamptz`), `interval_minutes` (`smallint`, e.g., `15` or `60`), `original_timestamp_raw`, and `source_timezone` (e.g., `Asia/Kolkata`, `UTC`). 15-minute IEX/SCADA intervals and 60-minute regional/weather intervals coexist cleanly without lossy resampling at rest.
5. **Explicit Units:** Every quantitative observation stores `unit` explicitly (`MW`, `MWh`, `kW`, `kWh`, `INR/MWh`, `W/m2`, `degC`). Never store unitless numbers.
6. **Composite-Key Tenant Consistency:** `organization_id` is enforced across `plant`, `plant_scenario`, `scenario_input_snapshot`, `battery_configuration`, `financial_assumption`, `financial_result`, `background_job`, and `report` using composite foreign keys `(entity_id, organization_id)` so a scenario or snapshot in Organization A can **never** reference a plant or assumption owned by Organization B.
7. **Immutable Scenario Input Snapshots:** Editing a draft `plant_scenario` or `financial_assumption` never alters historical simulation results. Every optimization/simulation job freezes an append-only `scenario_input_snapshot` (`snapshot_version`) linking plant limits, BESS parameters, tariff/market inputs, financial assumptions, source-file IDs, and software/solver versions. Future PostgreSQL migrations enforce immutability via insert-only role privileges and a `BEFORE UPDATE OR DELETE` trigger raising an exception.
8. **Async Job & Forecast Persistence:** Asynchronous batch/compute workflows are tracked in `background_job` (`job_id`, tenant scope, status, progress, timestamps, input/output refs, errors). ML backtests and forecasts persist run metadata in `forecast_run` and interval predictions (`P10`/`P50`/`P90`, baseline, actuals) in `forecast_prediction` (with optional Parquet archive URI for bulk research arrays).

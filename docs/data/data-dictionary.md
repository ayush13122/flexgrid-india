# Canonical Data Dictionary — FlexGrid India

**Status:** Milestone 0 Baseline (Source-specific header mappings to be populated during M1 workbook & PDF audits)  
**Template Reference:** [Data Dictionary Template](data-dictionary-template.md)  
**Related:** [Database Schema](../architecture/database-schema.md) | [Data Source Register](source-register.md)

---

## 1. Universal Provenance & Classification Fields

| Field Name | Data Type | Allowed Values / Format | Description |
|---|---|---|---|
| `source_id` | `UUID` / `TEXT` | e.g., `SRC-GRIDINDIA-VRE` | Foreign key to `data_source` identifying publisher and URL |
| `source_url` | `TEXT` | HTTPS URI | Official publisher endpoint or portal page |
| `retrieved_at_utc` | `TIMESTAMPTZ` | ISO 8601 UTC (`...Z`) | Exact UTC timestamp of ingestion download |
| `source_report_date` | `DATE` | `YYYY-MM-DD` | Date printed *inside* the source report (validated separately from filename) |
| `coverage_start_utc` | `TIMESTAMPTZ` | ISO 8601 UTC | Earliest interval covered by the source artifact |
| `coverage_end_utc` | `TIMESTAMPTZ` | ISO 8601 UTC | Latest interval covered by the source artifact |
| `source_timezone` | `TEXT` | IANA TZ (e.g., `Asia/Kolkata`, `UTC`) | Original timezone declared by the data provider |
| `interval_start_utc` | `TIMESTAMPTZ` | ISO 8601 UTC | Canonical start timestamp of the observation interval |
| `interval_minutes` | `SMALLINT` | `15`, `60`, `1440`, etc. | Duration of observation interval; never silently resampled at rest |
| `original_timestamp_raw` | `TEXT` | Verbatim string | Unmodified timestamp/block text from raw file for audit debugging |
| `spatial_granularity` | `TEXT` | `plant`, `station`, `state`, `regional_grid`, `national` | Physical aggregation scope; prevents regional-to-plant confusion |
| `output_classification` | `TEXT` | `measured`, `calculated`, `estimated`, `simulated` | Mandatory epistemic label on all API responses, UI series, and exports |
| `file_checksum_sha256` | `CHAR(64)` | Lowercase 64-char hex (`^[0-9a-f]{64}$`); `NULL` **only** when `manifest_status IN ('missing_upstream', 'missing_upstream_superseded')` | Cryptographic SHA-256 hash of raw source artifact. DB `CHECK` validates lowercase 64-hex syntax; ingestion & audit pipelines must independently recompute SHA-256 over actual raw file bytes to verify integrity & idempotency. |
| `manifest_status` | `TEXT` | `downloaded`, `parsed`, `missing_upstream`, `missing_upstream_superseded`, `parse_failed`, `quarantined`, `superseded` | Source-file lifecycle state (`missing_upstream` and `missing_upstream_superseded` carry `NULL` checksum; all file-bearing states including `superseded` retain non-NULL SHA-256) |
| `parser_version` | `TEXT` | Semantic version (e.g., `gridindia-pdf-v1.0`) | Version of adapter/parser that extracted the record |
| `transformation_version` | `TEXT` | Semantic version / Git SHA | Version of canonical normalization pipeline |
| `quality_flag` | `TEXT` | `valid`, `suspect`, `missing`, `corrected` | Outcome of automated quality checks |

---

## 2. Canonical Energy, Weather, Market & Curtailment Metrics

| Metric Identifier | Canonical Unit | Valid Domain / Bounds | Table | Notes & Unit Rules |
|---|---|---|---|---|
| `demand_power_mw` | `MW` | `>= 0` | `energy_observation` | Instantaneous or interval-average demand power |
| `demand_energy_mwh` | `MWh` | `>= 0` | `energy_observation` | Energy met/demanded over `interval_minutes` (never coerce to `MW` without dividing by `interval_minutes / 60`) |
| `solar_generation_mw` / `_mwh` | `MW` / `MWh` | `>= -0.05 * cap` (small inverter night draw allowed if flagged) | `energy_observation` | Negative nighttime values retained as evidence and explicitly flagged per `Solar-Forecasting` audit practice |
| `wind_generation_mw` / `_mwh` | `MW` / `MWh` | `>= -0.05 * cap` | `energy_observation` | Regional or plant wind generation |
| `poa_irradiance_w_m2` | `W/m2` | `0 <= x <= 1500` | `weather_observation` | Plane-of-array irradiance (user plant telemetry) |
| `ghi_w_m2` | `W/m2` | `0 <= x <= 1400` | `weather_observation` | Global horizontal irradiance (NASA POWER `ALLSKY_SFC_SW_DWN` — verify unit conversion from `W/m^2` vs `MJ/m^2/hr` in M1) |
| `ambient_temp_c` | `degC` | `-20 <= x <= 60` | `weather_observation` | 2-meter air temperature (NASA POWER `T2M`) |
| `wind_speed_10m_mps` / `50m` | `m/s` | `0 <= x <= 75` | `weather_observation` | Wind speed at documented hub/reference height |
| `mcp_inr_per_mwh` | `INR/MWh` | Numeric (`-20000 <= x <= 50000` configurable ceiling) | `market_price_observation` | IEX RTM Market Clearing Price (`Rs/MWh` = `INR/MWh`) |
| `mcv_mw` | `MW` | `>= 0` | `market_price_observation` | IEX RTM Market Cleared Volume |
| `curtailed_energy_mwh` | `MWh` | `>= 0` | `curtailment_evidence` | Explicitly documented VRE curtailment (retain `original_unit` such as `MU` alongside `MWh` conversion `1 MU = 1000 MWh`) |
| `tras_down_energy_mwh` | `MWh` | `>= 0` | `tras_down_record` | Ancillary `TRAS-Down` dispatch; **never** merged into `curtailed_energy_mwh` |

---

## 3. Canonical BESS Simulation & Financial Fields

| Field | Unit | Description |
|---|---|---|
| `power_rating_chg_mw` / `power_rating_dis_mw` | `MW` | Rated AC charge/discharge inverter power limits at BESS terminals |
| `energy_capacity_mwh` | `MWh` | Nameplate or beginning-of-year usable storage energy capacity |
| `charge_efficiency` / `discharge_efficiency` | `fraction (0..1]` | One-way AC-to-storage / storage-to-AC conversion efficiencies |
| `round_trip_efficiency` | `fraction (0..1]` | Derived `ROUND(charge_efficiency * discharge_efficiency, 4)` stored generated column; reporting summary only, never double-applied in SOC equations |
| `soc_min_pct` / `soc_max_pct` / `initial_soc_pct` | `fraction [0..1]` | Operating State-of-Charge window and initial SOC |
| `plant_aux_load_mw` / `bess_parasitic_load_mw` | `MW` | **Demand components:** plant auxiliary demand (retained in no-BESS baseline) vs. BESS-specific parasitic demand (`0` in no-BESS counterfactual) |
| `aux_load_mw` | `MW` | **Demand aggregate:** total auxiliary demand (`plant_aux_load_mw + bess_parasitic_load_mw`) |
| `solar_to_aux_mw` / `bess_to_aux_mw` / `grid_to_aux_mw` | `MW` | **Supply allocation:** renewable generation, BESS discharge, and grid import serving `aux_load_mw` (`aux_load_mw = solar_to_aux_mw + bess_to_aux_mw + grid_to_aux_mw`) |
| `direct_solar_export_mw` / `bess_export_mw` | `MW` | Direct renewable export vs. BESS discharge export across POI (`grid_export_mw = direct_solar_export_mw + bess_export_mw`) |
| `solar_charge_mw` / `grid_charge_mw` | `MW` | Renewable-sourced vs. grid-imported BESS charging power (`bess_charge_mw = solar_charge_mw + grid_charge_mw`) |
| `bess_charge_mw` / `bess_discharge_mw` | `MW` | Total interval BESS charge/discharge power at AC terminals (`bess_discharge_mw = bess_export_mw + bess_to_aux_mw`) |
| `grid_import_mw` / `grid_export_mw` | `MW` | Total POI import (`grid_charge_mw + grid_to_aux_mw`) and POI export (`direct_solar_export_mw + bess_export_mw`) |
| `curtailed_surplus_mw` | `MW` | Curtailed/clipped renewable surplus (`plant_gen_mw - direct_solar_export_mw - solar_charge_mw - solar_to_aux_mw`) |
| `soc_end_mwh` | `MWh` | Stored energy at end of `interval_start_utc + interval_minutes` |
| `annual_gross_arbitrage_inr` | `INR` | Incremental gross operating value from energy shifting before OPEX/CAPEX/augmentation/cash taxes |
| `annual_net_cash_flow_yr1_inr` | `INR` | After-tax net project cash flow (`pre-tax OCF - cash_tax_payable - augmentation_capex`; non-cash depreciation enters via tax shield only) |
| `npv_inr` | `INR` | Net Present Value over `horizon_years` at `discount_rate_pct` |
| `lcos_inr_per_mwh` | `INR/MWh` | Levelized Cost of Storage over discounted discharged energy |
| `simple_payback_years` / `discounted_payback_years` | `years` | Cumulative recovery period (`NULL` if never recovered within `horizon_years`) |

# Data Source Register

**Status:** Candidate sources; M1 must verify access, exact files, field semantics, temporal coverage, units, and licence/terms. A URL is not proof of completeness or reuse rights.

| Source | Candidate content | Expected granularity | Use | Verification required |
|---|---|---|---|---|
| GRID-INDIA Daily VRE reports | Daily VRE reporting, curtailment and TRAS-Down tables where present | Daily report; table-specific | Curtailment evidence | Internal report date, table labels, units, entity granularity, missing days, terms |
| Mendeley dataset y58jknpgs8/2 | Indian demand, solar and wind | Claimed hourly; audit workbooks | Regional analysis/forecasting | Actual files/date coverage, regions, timezone, units, licence |
| CEA | State/source-wise renewable generation | Daily/monthly/report-dependent | Cross-checks and trends | Exact report, revision, definitions, coverage |
| NASA POWER | Hourly weather/solar parameters | API grid/point data | Historical weather covariates | Parameters, grid point, UTC/local time, units, API limits |
| ERA5 / Copernicus | Historical reanalysis weather | Hourly, approx. 0.25-degree grid | Weather context | Access conditions, units, interpolation, timezone |
| IEX | Market prices/volumes, including RTM | Source-specific market block | Arbitrage scenarios | Historical export, fees/terms, block semantics |
| User plant telemetry | Generation, export, schedule, availability, curtailment instructions | Plant-specific | Plant feasibility | Consent, rights, schema, metering boundary, gaps |
| BESS vendor/project inputs | CAPEX, OPEX, efficiency, degradation, warranty | Project-specific | Engineering/finance | Dated source, AC/DC boundary, warranty conditions |

## Keep these concepts separate
- Measured renewable generation.
- Scheduled generation.
- Actual curtailment supported by source evidence and a defensible measurement/counterfactual boundary.
- TRAS-Down ancillary dispatch evidence (not automatically all curtailment).
- Potential surplus / flexibility risk (model estimate, not observation).
- Battery-shifted energy (simulation with physical constraints).

## Candidate source links
- GRID-INDIA VRE reports: https://grid-india.in/en/reports/daily-vre-report
- Mendeley hourly dataset: https://data.mendeley.com/datasets/y58jknpgs8/2
- CEA: https://cea.nic.in/
- NASA POWER hourly API: https://power.larc.nasa.gov/docs/services/api/temporal/hourly/
- ERA5: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels
- IEX RTM: https://www.iexindia.com/market-data/real-time-market/market-snapshot
- NREL SAM: https://sam.nlr.gov/battery-storage.html

## Required provenance fields
source_id, source_url, retrieved_at_utc, source_report_date, coverage_start, coverage_end, timezone, spatial_granularity, temporal_granularity, unit, licence_or_terms, file_checksum, parser_version, quality_status, transformation_version.
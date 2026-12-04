# Data Dictionary Template

| Field | Meaning |
|---|---|
| dataset_name | Stable dataset identifier |
| source_id | Source registry identifier |
| source_url | Publisher URL |
| retrieved_at_utc | Retrieval timestamp |
| source_report_date | Date printed inside report |
| coverage_start / coverage_end | Time range |
| timestamp_timezone | Source timezone |
| interval_start | Start of observation interval |
| interval_minutes | Interval duration |
| spatial_granularity | Plant/station/state/region/national |
| metric | Defined observation type |
| value | Numeric observation |
| unit | MW, MWh, INR/MWh, W/m², etc. |
| quality_flag | Valid/suspect/missing/corrected |
| transformation_version | Reproducible transformation |
| notes | Source-specific caveats |

Retain original source headers and document canonical mappings separately.
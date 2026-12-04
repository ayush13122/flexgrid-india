# Testing Strategy

## Ingestion
- Parser tests using small distributable fixtures.
- Report internal date vs filename/portal date validation.
- Missing-day and duplicate-report detection.
- Table schema, unit and numeric parsing.
- Retry/idempotency behavior and checksum manifest.

## Data quality
- Required columns, dtypes, ranges, missingness, duplicates.
- Timezone conversion and interval-boundary checks.
- No mixing MW/MWh or incompatible irradiance units.
- Regional vs plant-level granularity assertions.

## ML
- Chronological partitions.
- Baseline comparison.
- Leakage tests for target-derived features and future observations.
- Metrics reported with horizon and evaluation period.
- Reproducible seeds and model metadata.

## BESS and finance
- Energy balance and SOC recurrence.
- SOC stays within bounds.
- Charge/discharge power and energy limits.
- Round-trip losses applied once at documented boundary.
- No simultaneous charge/discharge unless explicitly prevented.
- No discharge beyond available stored energy.
- Degradation and usable capacity handled consistently.
- Financial outputs reproduce from displayed assumptions.

## API/UI
- Validation, auth/authorization, tenant isolation, errors.
- Schema and unit contract tests.
- Scenario workflow and comparison.
- Accessibility and responsive layouts.
- Security/dependency scans before deployment.
# ADR-002: Canonical UTC Time Semantics, Explicit Units & Evidence Separation

- **Date:** 2026-12-04
- **Status:** Accepted (M0 Baseline)

## Context
Indian power-system datasets mix `IST (UTC+05:30)` 15-minute market blocks (IEX), hourly regional time series (Mendeley/Grid-India), daily reports in `MU` (CEA/Grid-India), and satellite weather APIs (NASA POWER, whose Hourly API defaults to `LST` rather than `UTC`). Furthermore, industry discussions frequently conflate `TRAS-Down` dispatch, potential renewable surplus, and measured curtailment.

## Decision
1. Store all curated time-series timestamps in **`UTC` (`TIMESTAMPTZ`)** alongside `interval_minutes`, `original_timestamp_raw`, and `source_timezone`.
2. Enforce `time-standard=UTC` on all NASA POWER API requests.
3. Store explicit `unit` strings on every quantitative row; prohibit silent coercion between power (`MW`/`kW`) and energy (`MWh`/`kWh`).
4. Separate `curtailment_evidence`, `tras_down_record`, modelled surplus risk, and simulated BESS shifts across distinct tables and API classifications (`measured | calculated | estimated | simulated`).
5. Never hardcode a universal coal minimum operating level (such as `55%`); keep thermal minimum and ramp constraints configurable and source-backed.

## Alternatives Considered
- **Store everything in naive IST timestamps:** Rejected due to ambiguity across APIs (`UTC` vs `LST` vs `IST`) and risk of silent 30-minute or 5.5-hour alignment errors.
- **Collapse `TRAS-Down` into `curtailment_evidence`:** Rejected because `TRAS-Down` is an ancillary balancing dispatch instruction, not synonymous with all VRE curtailment.

## Consequences
- Slightly wider time-series schema (`original_timestamp_raw`, `source_timezone`, `interval_minutes`), yielding full auditability and zero silent unit/timezone bugs.

## Evidence / References
- [Data Dictionary](../data/data-dictionary.md)
- [Dataset Availability & Limitations](../data/dataset-availability-and-limitations.md)

# Product Requirements Document — FlexGrid India

**Status:** Draft for M0 review

## 1. Product summary
FlexGrid India is a decision-support SaaS prototype for renewable-energy integration and battery-storage planning. It combines public regional energy data, weather and market context, source-backed curtailment evidence where available, user-provided plant records, analytical models, and transparent BESS simulations.

It is not a grid-control system, utility dispatch platform, certified engineering design tool, or guarantee of commercial returns.

## 2. Problem
Developers and energy planners need to evaluate renewable output, demand, flexibility constraints, and whether storage at a particular connection point and operating profile is technically and financially plausible. Evidence is distributed across multiple datasets; actual curtailment and plant telemetry may be incomplete or non-public.

## 3. Target users
- Renewable project developers and IPPs.
- Solar/wind plant operators and asset managers.
- Storage developers and integrators.
- Energy analysts and consultants.
- Planning and research teams.

Initial MVP users are analysts and developers evaluating public regional datasets or user-supplied plant scenarios.

## 4. Product modes

### A. Grid Intelligence
- Browse regional demand and renewable-generation time series.
- Join weather context at defensible temporal/spatial resolution.
- Inspect reported curtailment and TRAS-Down evidence as separate categories.
- Display source coverage, missing periods, provenance, and methodology.
- Show modelled flexibility risk only when data and validation support it.

### B. Plant Feasibility
- Create a plant scenario with location, technology, capacity, and horizon.
- Upload time-series generation/export/dispatch data or use clearly labelled illustrative assumptions.
- Define export limits, connection constraints, tariff/market price, and project economics.
- Simulate candidate BESS power and energy ratings.
- Compare dispatch, energy losses, SOC, cycles, degradation, and cash flows.
- Export traceable reports with assumptions and limitations.

## 5. Core journeys
1. Analyst selects region/date range and inspects demand/generation with units and provenance.
2. Analyst opens a curtailment record and inspects source report, extraction status, units, and report date.
3. Developer creates a plant scenario, uploads a file, maps columns/units, and resolves validation errors.
4. Developer compares feasible battery configurations and dispatch schedules.
5. User asks the copilot to explain a result; it retrieves calculations and supporting records instead of inventing numbers.

## 6. Functional requirements
- FR-01 Source registry and ingestion audit.
- FR-02 Ingest regional demand and renewable generation.
- FR-03 Ingest historical weather via documented APIs.
- FR-04 Ingest market-price observations only within publisher terms.
- FR-05 Download/parse daily VRE reports and maintain a missing-report manifest.
- FR-06 Keep total VRE curtailment and TRAS-Down evidence separate.
- FR-07 Configurable data-quality rules.
- FR-08 Regional analytical queries and exports.
- FR-09 Plant scenarios and validated CSV uploads.
- FR-10 Deterministic BESS simulation with explicit constraints.
- FR-11 Candidate BESS sizing/dispatch optimization after simulator validation.
- FR-12 Transparent cash-flow calculations from explicit assumptions.
- FR-13 Serve forecasts with horizon, model version, and evaluation scope.
- FR-14 Contextual AI assistance with source-linked numerical answers.
- FR-15 Authentication and role-aware access before multi-user deployment.
- FR-16 Reproducible reports.

## 7. Non-functional requirements
Reproducibility, observability, idempotent ingestion, secure secret handling, explicit units, UTC-normalized timestamps, API validation, testability, accessibility, responsive UI, and documented deployment.

## 8. MVP boundaries
Included: regional analytics, daily curtailment evidence extraction, weather integration, CSV plant scenarios, deterministic BESS simulation, financial comparisons, forecasting only where labels and validation support it, and explanatory AI assistance.

Excluded: live SCADA control, automatic dispatch to real assets, nationwide plant-level curtailment map without evidence, guaranteed payback, certified bankable design, and unsupported real-time telemetry.

## 9. Success criteria
- Sources, coverage, units, timezone, granularity, licence and limitations documented.
- Measured curtailment, TRAS-Down, estimated risk and simulations never conflated.
- BESS simulation passes energy-balance and SOC tests.
- Forecasts evaluated chronologically against baselines.
- Financial outputs are reproducible from displayed assumptions.
- Core workflows run from documented instructions.
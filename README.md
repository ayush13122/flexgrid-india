# FlexGrid India

AI-powered renewable energy intelligence, curtailment evidence, battery storage optimization, and financial decision support.

FlexGrid India is an engineering-led SaaS portfolio product for renewable energy developers, plant operators, analysts, and energy planners. It combines public regional energy data, weather and market context, source-backed curtailment evidence where available, user-provided plant records, analytical models, and transparent BESS simulations.

> **Evidence first:** the platform distinguishes measured source data, deterministic calculations, ML estimates, and user-defined simulations. Predicted surplus must never be presented as measured curtailment; regional data must never be presented as plant-level telemetry.

## Product modes

### Grid Intelligence
- Explore regional demand and renewable generation.
- Analyse weather and market context.
- Inspect reported VRE curtailment and TRAS-Down evidence as separate categories.
- View data coverage, provenance, missing periods, and methodology.
- Estimate flexibility risk only where data and validation support it.

### Plant Feasibility
- Define location, technology, capacity, generation profile, export constraints, and tariff assumptions.
- Simulate BESS power (MW), energy (MWh), state of charge, efficiency, degradation, and dispatch.
- Compare investment and operating scenarios with transparent assumptions.

## Career-relevant engineering evidence

| Role | Evidence |
|---|---|
| ML Intern | Time-series baselines, forecasting, leakage-safe validation, model evaluation |
| Data Analyst | Python EDA, SQL, KPIs, Power BI |
| Data Engineer | Source ingestion, ETL, data quality, lineage, reproducible pipelines |
| Backend Developer | FastAPI, PostgreSQL, authentication, validation, documented APIs, tests |
| Full-Stack Developer | Next.js, TypeScript, workflows, API integration |
| AI Engineer | Grounded assistant, retrieval, tool calling, source-linked explanations |

## Repository status
**Current milestone: M0 — Product foundation and architecture.**

This repository starts documentation-first. Application code, model training, and large data acquisition are deferred until source semantics and architecture are reviewed.

- [PRD](docs/product/PRD.md)
- [SRS](docs/product/SRS.md)
- [System architecture](docs/architecture/system-architecture.md)
- [Data source register](docs/data/source-register.md)
- [Roadmap](docs/roadmap/implementation-roadmap.md)
- [Engineering rules](AGENTS.md)

## Related prior work
The owner's separate solar forecasting project is a read-only reference: https://github.com/ayush13122/Solar-Forecasting. FlexGrid must not claim that project's results as its own.

## Clone
```powershell
git clone https://github.com/ayush13122/flexgrid-india.git
cd flexgrid-india
```

No secrets, API credentials, or large raw datasets belong in Git.
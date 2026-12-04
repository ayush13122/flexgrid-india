# FlexGrid India

AI-powered renewable energy intelligence, curtailment evidence, battery storage optimization, and financial decision support.

FlexGrid India is an engineering-led SaaS portfolio product for renewable energy developers, plant operators, analysts, and energy planners. It combines public regional energy data, weather and market context, source-backed curtailment evidence where available, user-provided plant records, analytical models, and transparent BESS simulations.

> **Evidence first:** distinguish measured source data, deterministic calculations, ML estimates, and simulations. Predicted surplus is not measured curtailment; regional data is not plant-level telemetry.

## Product modes
- **Grid Intelligence:** regional demand and renewable generation; weather/market context; source-backed curtailment and TRAS-Down evidence kept separate; data coverage and uncertainty.
- **Plant Feasibility:** user-provided plant profiles, export constraints and tariffs; BESS MW/MWh sizing, SOC, dispatch, efficiency, degradation and transparent financial scenarios.

## Role-relevant engineering evidence
| Role | Evidence |
|---|---|
| ML Intern | Time-series baselines, forecasting, leakage-safe validation, model evaluation |
| Data Analyst | Python EDA, SQL, KPIs, Power BI |
| Data Engineer | Ingestion, ETL, data quality, lineage, reproducible pipelines |
| Backend Developer | FastAPI, PostgreSQL, auth, validation, APIs, tests |
| Full-Stack Developer | Next.js, TypeScript, product workflows, API integration |
| AI Engineer | Grounded assistant, retrieval, tool calling, source-linked explanations |

## Status
**Current milestone: M0 — Product foundation and architecture.** This repository starts documentation-first. Application code, model training, and large data acquisition are deferred until source semantics and architecture are reviewed.

- [PRD](docs/product/PRD.md)
- [SRS](docs/product/SRS.md)
- [System architecture](docs/architecture/system-architecture.md)
- [Data source register](docs/data/source-register.md)
- [Roadmap](docs/roadmap/implementation-roadmap.md)
- [Engineering rules](AGENTS.md)

## Related prior work
Separate read-only reference: https://github.com/ayush13122/Solar-Forecasting. FlexGrid must not claim the prior project's datasets or results as its own.

## Clone
```powershell
git clone https://github.com/ayush13122/flexgrid-india.git
cd flexgrid-india
```

Never commit secrets, API credentials, private customer records, or large raw datasets.

# FlexGrid India

AI-powered renewable energy intelligence, curtailment evidence, battery storage optimization, and financial decision support.

FlexGrid India is an engineering-led SaaS portfolio product for renewable energy developers, plant operators, analysts, and energy planners. It combines public regional energy data, weather and market context, source-backed curtailment evidence where available, user-provided plant records, analytical models, and transparent BESS simulations.

> **Evidence first:** distinguish measured source data, deterministic calculations, ML estimates, and simulations. Predicted surplus is not measured curtailment; regional data is not plant-level telemetry.

## Product modes
- **Grid Intelligence:** regional demand and renewable generation; weather/market context; source-backed curtailment and `TRAS-Down` evidence kept separate; data coverage and uncertainty.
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
**Milestone 0: Approved — Product foundation and system architecture complete.** Milestone 1 (dataset research) has not started and requires your explicit approval. This repository starts documentation-first; application code, model training, and large data acquisition remain gated by the milestone roadmap.

See [Project Status & Milestone Tracker](docs/PROJECT_STATUS.md) for the full M0 deliverable checklist.

### Documentation Map
- **Product & Requirements:** [PRD](docs/product/PRD.md) | [SRS](docs/product/SRS.md) | [Business & Customer Analysis](docs/product/business-and-customer-analysis.md)
- **Architecture & Database:** [System Architecture](docs/architecture/system-architecture.md) | [Data Model & ERD](docs/architecture/data-model.md) | [Database Schema](docs/architecture/database-schema.md) | [Frontend Architecture](docs/architecture/frontend-architecture.md) | [AI Chatbot Architecture](docs/architecture/ai-chatbot-architecture.md)
- **Data Governance & ETL:** [Data Source Register](docs/data/source-register.md) | [Dataset Availability & Limitations](docs/data/dataset-availability-and-limitations.md) | [Data Dictionary](docs/data/data-dictionary.md) | [Data Dictionary Template](docs/data/data-dictionary-template.md) | [Ingestion & ETL Architecture](docs/data/ingestion-and-etl-architecture.md)
- **ML & Optimization:** [ML Strategy](docs/ml/ml-strategy.md) | [BESS & Financial Optimization](docs/optimization/bess-and-financial-optimization.md)
- **API, Security, Testing & Deployment:** [API Guidelines](docs/api/api-guidelines.md) | [Backend API Architecture](docs/api/backend-api-architecture.md) | [Security & Secrets Plan](docs/security/security-baseline.md) | [Testing Strategy](docs/testing/testing-strategy.md) | [Deployment Plan](docs/deployment/deployment-plan.md)
- **Governance, Decisions & Roadmap:** [Risk & Assumptions Register](docs/risks/risk-register.md) | [Implementation Roadmap](docs/roadmap/implementation-roadmap.md) | [ADRs](docs/decisions/README.md) | [Engineering Rules](AGENTS.md)

## Related prior work
Separate read-only reference: https://github.com/ayush13122/Solar-Forecasting. FlexGrid must not claim the prior project's datasets or results as its own.

## Clone
```powershell
git clone https://github.com/ayush13122/flexgrid-india.git
cd flexgrid-india
```

Never commit secrets, API credentials, private customer records, or large raw datasets.

# Implementation Roadmap

| Milestone | Scope | Exit evidence |
|---|---|---|
| M0 | Product foundation and architecture | PRD, SRS, architecture, source register, ERD, risks, standards |
| M1 | Dataset research/acquisition | Source audit, sample downloads, actual coverage, licences, field maps |
| M2 | Automated ingestion | Idempotent adapters, report downloader, PDF parser, manifest, retries/logs |
| M3 | Data quality/master data | Canonical schema, quality reports, migrations, integration tests |
| M4 | Analytics and BI | EDA, SQL views, KPI definitions, Power BI model |
| M5 | ML forecasting/risk | Baselines, chronological splits, metrics, residual analysis, model cards |
| M6 | BESS and financial optimization | Simulator, constraints, optimization tests, scenario economics |
| M7 | Backend | FastAPI routes, auth, persistence, OpenAPI, API tests |
| M8 | Frontend/copilot | Responsive UI, workflows, grounded assistant and evaluation |
| M9 | Production and portfolio | CI/CD, Docker, deployment, security/performance checks, docs/demo |

## Gate policy
- Screenshots alone do not satisfy code/data acceptance.
- Every milestone includes exact test commands and actual outputs.
- Failed checks return to the current milestone.
- User approval is required before proceeding to the next milestone.
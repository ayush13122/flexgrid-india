# Implementation Roadmap — FlexGrid India

**Status:** M0 approved.  
**Project Status Tracker:** [PROJECT_STATUS.md](../PROJECT_STATUS.md)

---

## 1. Milestone Plan (M0 – M9)

| Milestone | Scope & Key Deliverables | Target Roles Evidenced | Exit Evidence & Gate Criteria |
|---|---|---|---|
| **M0** *(Current)* | **Product Foundation & System Architecture:** PRD, SRS, business/customer analysis, system & Mermaid architecture, source register, dataset availability/limitations probe, ERD, DB schema, data dictionary, ETL/ML/optimization/API/frontend/AI/security/testing/deployment designs, ADRs, risks & assumptions | All 6 roles (Architecture & Governance) | All 20 M0 docs complete, internal links & Mermaid diagrams verified, repo structure clean, user approval received |
| **M1** | **Dataset Research & Sample Acquisition Audit:** Inspect rendered Grid-India portal & sample PDFs across months; download & audit Mendeley workbooks (reconcile 2023 vs. 2025 & licence); verify CEA active endpoints; test NASA POWER `UTC` point pull; inspect IEX export format | Data Engineer, Data Analyst | Written M1 Source Audit Reports (real schemas, units, date ranges, missingness, licences) — zero fabricated metrics |
| **M2** | **Automated Ingestion & Raw Manifest Pipeline:** Build isolated source adapters, monthly Grid-India PDF downloader + multi-layout parser, internal-date validator, missing-day manifest, NASA POWER UTC client, retries/checksums/idempotency | Data Engineer | Reproducible CLI ingestion commands, parser fixture tests passing, checksum manifest populated |
| **M3** | **Canonical Data Model, Migrations & Quality Engine:** Implement PostgreSQL schema + Alembic migrations, UTC/interval/unit normalizers, `data_quality_issue` checks, validated user CSV/IEX uploader | Data Engineer, Backend Developer | `alembic upgrade head` clean, integration & quality-gate tests passing |
| **M4** | **Exploratory Data Analysis, SQL Analytics & Power BI:** Regional & weather EDA reports, documented SQL KPI views (`vw_*`), Power BI star-schema Parquet/CSV exports & `.pbix` semantic model | Data Analyst | Executed EDA notebooks/reports, SQL view tests, Power BI export validation |
| **M5** | **ML Forecasting & Flexibility Risk (Chronological):** Persistence/seasonal baselines, `pvlib` solar geometry + LightGBM/XGBoost pipelines, leakage tests, residual/SHAP analysis, model cards | ML Intern | Chronological holdout metrics beating baselines, leakage Pytest passing, documented caveats |
| **M6** | **Deterministic BESS Simulator, Optimizer & Finance:** Pure-Python BESS simulator, candidate `OR-Tools` vs. `SciPy HiGHS` MILP dispatch/sizing benchmark & engine, configurable thermal flexibility screening, INR cash-flow calculator (gross vs. net) | Energy Systems / Backend / Data Analyst | 100% solar-conservation/SOC/RTE/degradation Pytest invariants passing, solver benchmark & financial cross-checks |
| **M7** | **FastAPI Backend, Auth & Multi-Tenant APIs:** `/api/v1` modular monolith, Argon2id/JWT + PostgreSQL RBAC, async compute worker, OpenAPI docs, tenant-isolation & contract tests | Backend Developer | Full Pytest API + auth/tenant-isolation suite passing, OpenAPI spec validated |
| **M8** | **Next.js Frontend & Grounded AI Copilot:** Mode A & Mode B SaaS UI, upload/column mapper, interactive BESS/finance charts, provenance badges, Gemini RAG + allow-listed tool calling + refusal eval | Full-Stack Developer, AI Engineer | Frontend unit/E2E Playwright tests passing, AI grounding & refusal evaluation suite passing |
| **M9** | **Production Hardening, CI/CD & Portfolio Release:** Docker Compose + cloud deployment, GitHub Actions CI, security scans (`pip-audit`/`npm audit`), backup/restore drill, final demo walkthrough | All 6 roles (DevOps / Full-Stack) | Green CI, verified backup/restore log, deployed demo (after explicit user approval) |

---

## 2. Gate Policy (Mandatory)

1. **No Jumping Ahead:** Work proceeds strictly one approved milestone at a time.
2. **Code/Data Over Screenshots:** UI screenshots never substitute for passing unit, physics, leakage, migration, and API tests.
3. **Exact Verification Reporting:** Every milestone handoff includes changed files, architectural decisions, exact test commands run, and actual outputs.
4. **Approval Gate:** Stop after completing each milestone for user review before starting the next milestone.

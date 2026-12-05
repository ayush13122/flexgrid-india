# Deployment Architecture & Power BI Integration Plan — FlexGrid India

**Status:** M0 approved; containerization and CI/CD implementation remain scheduled across M2–M9.  
**Related:** [System Architecture](../architecture/system-architecture.md) | [Security Plan](../security/security-baseline.md)

---

## 1. Local Development Topology (M1–M8)

```text
Developer Machine / Docker Compose
├── postgres:16              # Canonical & scenario store (port 5432, local named volume)
├── backend (FastAPI)        # Uvicorn dev server (port 8000, reads .env)
├── worker (Python batch)    # Scheduled/CLI PDF ingestion, ML & MILP background jobs
├── frontend (Next.js)       # App Router dev server (port 3000)
└── data/{raw,interim,processed}/  # Local storage outside Git (.gitignore enforced)
```

---

## 2. Target Cloud / Portfolio Deployment Topology (M9)

```mermaid
flowchart LR
  User["Browser / Analyst"] --> FE["Hosted Next.js Frontend"]
  FE -->|HTTPS /api/v1| API["Containerized FastAPI Service"]
  API --> PG[("Managed PostgreSQL + Daily Backups")]
  API --> OBJ[("Object Storage (Raw PDFs & Uploads)")]
  WRK["Containerized Worker & Monthly Cron"] --> PG
  WRK --> OBJ
  SM["Cloud Secret Manager"] -.-> API
  SM -.-> WRK
  PG --> PBI["Power BI (Read-Only Views & Curated Parquet/CSV)"]
  API --> LOG["Structured Logs & Health Alerts"]
```

### Component Deployment Choices
- **Frontend:** Hosted Next.js (e.g., Vercel or containerized Node runtime) communicating over HTTPS with CORS locked to the frontend domain.
- **Backend & Async Worker:** Containerized Python FastAPI + worker images built via multi-stage Dockerfiles (`python:3.11-slim`) deployed on container PaaS (e.g., Cloud Run / Fly.io / Render / Railway).
- **Database:** Managed PostgreSQL 16+ with automated daily snapshots, point-in-time recovery (if supported), and Alembic migrations executed as a pre-deploy release step.
- **Object Storage:** S3-compatible bucket (AWS S3 / Cloudflare R2 / MinIO locally) storing immutable raw PDFs, workbooks, and tenant CSV uploads—never stored inside container ephemeral disks.
- **Scheduled Ingestion:** Monthly cron/scheduler trigger invoking the Grid-India VRE report downloader & NASA POWER refresh worker with idempotency and failure alerts.

---

## 3. Power BI Integration Architecture (User Decision #3)

Per Milestone 0 architecture decision, Power BI integration adopts a **two-track, flexible approach**:

1. **Primary MVP Track — Curated CSV / Parquet Export Packages:**
   - ETL/analytics jobs output versioned, schema-stable Parquet and CSV star-schema tables (`dim_region`, `dim_source`, `fact_regional_energy_hourly`, `fact_curtailment_evidence`, `fact_tras_down`, `fact_scenario_summary`) into `data/processed/powerbi/` (or downloadable ZIP/bucket URLs).
   - Works seamlessly with Power BI Desktop offline without opening public database ports.
2. **Live / Cloud Track — Documented Read-Only PostgreSQL Views:**
   - Dedicated read-only role (`flexgrid_bi_ro`) granted `SELECT` exclusively on curated public Mode A views (`vw_regional_hourly_energy`, `vw_curtailment_evidence_audit`, `vw_tras_down_audit`, `vw_ingestion_manifest`)—**never** exposing private tenant `plant`/`app_user` tables.
   - Enables direct PostgreSQL connector refresh in cloud/on-prem gateway deployments when needed.

---

## 4. CI/CD & Release Gates (GitHub Actions)

- **CI (`ci.yml`):** Triggers on PRs and pushes to `main` — runs `ruff`, `mypy`, `pytest` (with Postgres service container), Next.js `tsc` + `vitest` + `next build`, and Markdown link checks.
- **Release Checklist before Public Deployment:**
  1. All CI checks pass on tagged release.
  2. Zero secrets or large datasets in repository history.
  3. Alembic `upgrade` / `downgrade` verified cleanly.
  4. Documented backup & restore drill executed against a test PostgreSQL instance.
  5. Illustrative/demo scenarios clearly watermarked; disclaimers visible.

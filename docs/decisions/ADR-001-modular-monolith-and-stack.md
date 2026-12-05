# ADR-001: Modular Monolith Backend & Core Technology Stack

- **Date:** 2026-12-04
- **Status:** Accepted (M0 Baseline)

## Context
FlexGrid India must serve regional Grid Intelligence (Mode A), Plant Feasibility & BESS simulation (Mode B), ML forecasting, Power BI exports, and a grounded AI assistant while demonstrating clean engineering across data engineering, backend, frontend, ML, and AI roles.

## Decision
Adopt a **Python FastAPI Modular Monolith** with **PostgreSQL**, isolated **async batch/compute workers**, and a **Next.js (TypeScript, Tailwind CSS)** frontend. Power BI consumes **curated CSV/Parquet exports** and **documented read-only PostgreSQL views**.

## Alternatives Considered
1. **Separate Microservices from Day 1:** Rejected because premature network boundaries, distributed tracing, and multi-repo CI slow down solo/small-team iteration without MVP scaling demand.
2. **Streamlit-Only App:** Used successfully in the prior `Solar-Forecasting` reference project, but insufficient for multi-tenant RBAC, versioned `/api/v1` REST contracts, async MILP job queues, and SaaS UX.

## Consequences
- Clean internal module interfaces (`ingestion`, `quality`, `grid_intel`, `plants`, `bess`, `finance`, `forecasts`, `copilot`, `exports`) enable future extraction of heavy workers without rewriting business logic.
- Power BI remains decoupled from transactional tables via curated exports and read-only views.

## Evidence / References
- [System Architecture](../architecture/system-architecture.md)
- [Deployment Plan](../deployment/deployment-plan.md)

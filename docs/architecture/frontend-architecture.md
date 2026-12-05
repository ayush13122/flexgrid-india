# Frontend Module Architecture — FlexGrid India

**Status:** Milestone 0 Design Specification (Implementation starts M8; do not start coding in M0)  
**Related:** [PRD](../product/PRD.md) | [System Architecture](system-architecture.md) | [Backend API](../api/backend-api-architecture.md)

---

## 1. Framework & Visual Design Philosophy

- **Stack:** Next.js (App Router), TypeScript (strict mode), Tailwind CSS, TanStack Query (server state & job polling), and declarative charting (Recharts / ECharts or Plotly for dense hourly/15-min series).
- **Design Standard:** Clean, high-clarity enterprise SaaS aesthetic optimized for energy analysts and developers—dark/light contrast compliance (WCAG AA), tabular numeric alignment (`tabular-nums`), persistent unit labels on every axis/KPI card, and unambiguous epistemic badges.

---

## 2. Application Route & Module Map

```text
frontend/src/
  app/
    (public)/
      page.tsx                  # Product overview + Mode A / Mode B entry
      grid-intelligence/        # Mode A workspace (regional series, curtailment, TRAS-Down)
      sources/                  # Data Source Register, coverage & missing-report manifest
    (workspace)/
      scenarios/                # Mode B scenario list, plant setup & comparison hub
      scenarios/[id]/
        upload/                 # CSV/XLSX upload, column/unit mapper & QA error drawer
        bess/                   # BESS sizing sweep, SOC & dispatch schedule explorer
        finance/                # Gross vs net cash-flow waterfall, NPV/IRR/LCOS & assumptions
      forecasts/                # Chronological ML forecasts, baselines & error slices
      exports/                  # Power BI export builder & reproducible reports
  components/
    provenance/                 # OutputBadge ("Measured" | "Calculated" | "Estimated" | "Simulated")
    charts/                     # Synchronized time-series, dispatch stack, SOC curve, cash-flow
    copilot/                    # Slide-over Grounded AI Assistant drawer with citation links
    layout/                     # Sidebar nav, active org switcher, disclaimers banner
  lib/
    api-client.ts               # Typed OpenAPI-derived REST client + request_id propagation
    units.ts                    # Display formatting only (never silent conversion of backend units)
```

---

## 3. Critical UI Guardrails (Scientific Integrity in UX)

1. **Mandatory Epistemic Badges:** Every chart header, KPI tile, and table renders a color-coded badge:
   - `Measured` (source-reported observation)
   - `Calculated` (deterministic arithmetic / completeness / financial roll-up)
   - `Estimated` (ML model with hover tooltip showing `eval_start..eval_end` & `MAE`/`RMSE`)
   - `Simulated` (scenario-driven BESS / flexibility run with link to `scenario_input_snapshot_id`)
2. **Curtailment vs. `TRAS-Down` Isolation:** Mode A renders documented VRE curtailment and `TRAS-Down` dispatch in **distinct tabs/panels** with an explicit methodological tooltip explaining why `TRAS-Down` is not synonymous with all RE curtailment.
3. **Illustrative Data Watermark:** Any Mode B scenario using an illustrative/synthetic template displays a persistent top banner: *"Illustrative Scenario Data — Not Measured Plant Telemetry."*
4. **Timezone & Unit Clarity:** User can toggle display timezone (`IST (UTC+05:30)` vs. `UTC`) cleanly without mutating canonical backend data, and every chart tooltip shows both value + exact unit (`MW`, `MWh`, `INR/MWh`).
5. **Async Job Polling UX:** Long-running MILP optimization jobs render deterministic progress states (`queued` -> `solving` -> `verifying physics` -> `complete`) via TanStack Query polling.

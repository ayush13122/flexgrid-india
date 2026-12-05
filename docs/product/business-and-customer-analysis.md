# Business Problem & Target Customer Analysis — FlexGrid India

**Status:** M0 approved.  
**Parent Document:** [Product Requirements Document (PRD)](PRD.md)

---

## 1. Industry & Business Problem

India's electricity grid is undergoing rapid variable renewable energy (VRE) expansion alongside emerging Energy Storage Systems (ESS) tenders (standalone BESS, Firm and Dispatchable Renewable Energy [FDRE], Peak Power, and Round-The-Clock [RTC] renewable supply). However, developers, plant operators, and analysts face five recurring analytical bottlenecks:

1. **Fragmented Public Evidence:** Regional demand and renewable generation sit in academic/Grid-India releases, daily curtailment and ancillary (`TRAS-Down`) tables are locked inside daily PDF reports, state/source totals sit on CEA portals, weather reanalysis lives in NASA POWER / Copernicus ERA5 APIs, and short-term market prices (`RTM` / `DAM`) sit in 15-minute IEX snapshots.
2. **Conflation of Distinct Physical & Regulatory Concepts:** Market commentary frequently confuses *potential renewable surplus* (high VRE minus low net load), *TRAS-Down ancillary dispatch* (system balancing instruction), and *true VRE curtailment* (technical grid/transmission constraint or economic backing down). Making investment decisions on conflated metrics misprices storage value.
3. **Opaque Storage & Financial Spreadsheets:** Early-stage BESS feasibility is commonly done in ad-hoc spreadsheets that omit round-trip efficiency asymmetry, state-of-charge (SOC) headroom, cycle/calendar degradation, export feeder limits, or configurable thermal-flexibility constraints—and frequently conflate gross arbitrage spread with net project cash flow.
4. **Plant vs. Regional Granularity Traps:** Analysts sometimes scale down regional load/generation profiles to estimate plant-level clipping or curtailment without accounting for site-specific feeder limits, irradiance, or inverter AC/DC ratios.
5. **Unreproducible AI & BI Reporting:** Generic LLM chatbots hallucinate tariffs, capacities, or payback numbers when asked about storage economics because they are disconnected from deterministic calculation engines and audited data lineage.

**FlexGrid India's Core Value Proposition:** Provide a single, auditable SaaS decision-support workspace that unifies public Indian grid intelligence (Mode A) with plant-level BESS engineering & financial feasibility (Mode B)—enforcing strict separation between measured facts, ML forecasts, and scenario simulations.

---

## 2. Target Customer Segments & Personas

### Segment 1: Renewable Energy Developers & IPPs (Primary Commercial Buyer)
- **Profile:** Project development and commercial strategy teams evaluating co-located Solar+BESS, Wind+BESS, Hybrid, or FDRE projects across high-RE Indian states (e.g., Rajasthan, Gujarat, Tamil Nadu, Karnataka, Maharashtra, Andhra Pradesh).
- **Pain Points:**
  - Determining optimal BESS MW/MWh sizing against substation export caps and time-of-day tariff/RTM spreads.
  - Quantifying how much clipped or potentially surplus energy is actually recoverable within battery C-rate and SOC limits.
  - Running rapid sensitivity analyses on battery CAPEX (`INR/kWh`), degradation, and augmentation schedules before engaging bankable engineering consultants.
- **Jobs to Be Done (JTBD):**
  - *"Upload my site's hourly/15-min generation profile and substation export limit, test 2-hour vs. 4-hour BESS configurations, and get a defensible cash-flow comparison with every assumption exposed."*
- **Key FlexGrid Mode:** Mode B (Plant Feasibility) + Mode A regional context.

### Segment 2: Solar/Wind Plant Operators & Asset Managers
- **Profile:** Operations and performance teams managing commissioned utility-scale or C&I open-access renewable plants.
- **Pain Points:**
  - Assessing whether retrofitting BESS at an existing plant reduces evening penalty/deviation exposure or shifts daytime oversupply.
  - Auditing historical plant generation against local weather/irradiance (NASA POWER / ERA5) to separate weather dips from operational losses.
- **Jobs to Be Done (JTBD):**
  - *"Ingest historical plant CSV exports, validate missing intervals and unit consistency, compare generation against weather covariates, and test retrofit storage dispatch schedules."*
- **Key FlexGrid Mode:** Mode B (Plant Feasibility) + ML weather/intraday baselines.

### Segment 3: Battery Storage Developers, EPCs & System Integrators
- **Profile:** Pre-sales engineers and techno-economic analysts sizing containerized BESS solutions for utility tenders and C&I behind-the-meter or open-access clients.
- **Pain Points:**
  - Explaining why nominal MWh does not equal usable annual shifted MWh (SOC window, charge/discharge efficiency, calendar + cycle fade, auxiliary losses).
  - Communicating realistic payback and Levelized Cost of Storage (LCOS) transparently to clients.
- **Jobs to Be Done (JTBD):**
  - *"Demonstrate feasible 15-min/hourly charge-discharge schedules over a representative year and export assumption-locked technical/financial summaries."*
- **Key FlexGrid Mode:** Mode B (BESS Optimizer & Financial Comparator).

### Segment 4: Energy Analysts, Consultants & Grid Planners
- **Profile:** Policy analysts, grid researchers, and advisory consultants tracking VRE integration across India's five regional grids (NR, WR, SR, ER, NER).
- **Pain Points:**
  - Manually downloading hundreds of Grid-India Daily VRE PDFs and reconciling shifting table structures or date mismatches.
  - Maintaining clean, reproducible SQL/Power BI datasets that trace back to exact report dates and source URLs.
- **Jobs to Be Done (JTBD):**
  - *"Query audited regional demand, solar, wind, and Grid-India curtailment/`TRAS-Down` evidence with gap manifests, and connect Power BI directly to curated exports or views."*
- **Key FlexGrid Mode:** Mode A (Grid Intelligence) + Power BI exports/views.

---

## 3. Competitive & Alternative Landscape

| Alternative | Strengths | Gaps FlexGrid India Addresses |
|---|---|---|
| **Spreadsheets (Excel)** | Flexible, ubiquitous | Fragile formulas, no time-series provenance, no MILP dispatch solver, easy to mix units (`MW`/`MWh`) or hide assumptions |
| **NREL SAM (Desktop)** | High-fidelity physics & open-source (`PySAM`) | Desktop-first, US-centric tax/tariff defaults (ITC/MACRS), no native Grid-India PDF ingestion, no multi-tenant SaaS or grounded AI copilot |
| **Commercial Power-System Suites (PLEXOS / HOMER)** | Industry-standard dispatch/capacity planning | High licensing cost, steep learning curve, not tailored to Indian Grid-India VRE reports or SaaS collaboration |
| **Generic BI Dashboards / LLM Wrappers** | Quick visuals or conversational UX | No deterministic BESS physics, prone to hallucinating financial returns, often conflate surplus with measured curtailment |

---

## 4. Product Positioning & Commercial Readiness Strategy

1. **MVP Positioning (Portfolio & Early Adopter Stage):** Open, transparent engineering-grade SaaS prototype running on verified public Indian datasets and user-uploaded plant CSVs, clearly watermarked as *planning & decision support* (not certified investment advice).
2. **Trust as a Differentiator:** Unlike black-box "AI energy predictors," FlexGrid India earns analyst trust by exposing:
   - Missing-report manifests (never fabricating missing days).
   - Data provenance badges (`measured` vs. `calculated` vs. `estimated` vs. `simulated`).
   - Exact model evaluation windows, chronological splits, and error metrics (`MAE`, `RMSE`) alongside simple baselines.
   - Complete financial input tables alongside every NPV/IRR/payback output.
3. **Future SaaS Evolution (Post-MVP):** Organization workspaces, role-based access control, scheduled automated report pipelines, authorized market feed connectors, and multi-scenario portfolio management.

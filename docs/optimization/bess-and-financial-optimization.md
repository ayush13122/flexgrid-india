# BESS & Financial Optimization Strategy — FlexGrid India

**Status:** Milestone 0.3 Corrected Architecture Specification (Implementation in M6; zero solver packages installed in M0)  
**Related:** [PRD](../product/PRD.md) | [SRS](../product/SRS.md) | [Database Schema](../architecture/database-schema.md) | [ADR-003](../decisions/ADR-003-optimization-solver-ortools.md) | [NREL SAM Reference](../data/source-register.md)

---

## 1. Engineering & Scientific Requirements

Every Mode B BESS simulation and optimization run must produce **`simulated`** / **`calculated`** outputs that satisfy physical conservation laws, dimensional consistency, and full assumption transparency:

1. **Physical vs. Commercial Separation:**
   - **Physical Hardware & Grid Limits (Invariants):** Rated charge/discharge power ($P_{\text{rated}}^{\text{chg}}, P_{\text{rated}}^{\text{dis}}$ in `MW`), beginning-of-life energy capacity ($E_{\text{nom}}$ in `MWh`), degraded annual usable capacity ($E_{\text{usable}, y}$ in `MWh`), one-way charging efficiency ($\eta_c \in (0, 1]$, dimensionless), one-way discharging efficiency ($\eta_d \in (0, 1]$, dimensionless), derived round-trip efficiency ($\text{RTE} = \eta_c \cdot \eta_d$, dimensionless—used for reporting only, never applied a second time), hourly self-discharge rate ($\sigma_{\text{self}} \ge 0$ in `1/h` with $\sigma_{\text{self}} \Delta t < 1$), SOC operating bounds ($\text{SOC}_{\min}, \text{SOC}_{\max}, \text{SOC}_0 \in [0, 1]$), power ramp limits, cycle/throughput degradation, and decomposed site auxiliary demand ($L_t^{\text{aux}} = L_t^{\text{plant\_aux}} + L_t^{\text{bess\_par}}$ in `MW`, explicitly separating plant auxiliary demand from BESS-specific parasitic demand).
   - **Commercial & Regulatory Operating Assumptions (Configurable per Scenario):** Point-of-interconnection (POI) export limit ($P_{\text{export}}^{\max}$ in `MW`), POI import limit ($P_{\text{import}}^{\max}$ in `MW`), **grid-charging policy** (`allow_grid_charging` $\alpha_{\text{grid\_chg}} \in \{0, 1\}$ — explicitly distinguishing **Solar/RE-Only Charging** $\alpha_{\text{grid\_chg}}=0$ vs. **Grid-Charging Permitted** $\alpha_{\text{grid\_chg}}=1$ without silently defaulting one for all users), **simultaneous POI import/export policy** (`allow_simultaneous_grid_io` $\alpha_{\text{sim\_io}} \in \{0, 1\}$ depending on net-metering vs. separate feeder metering), auxiliary-load supply policy, and buy/sell tariffs or IEX price series ($\pi_t^{\text{sell}}, \pi_t^{\text{buy}}$ in `INR/MWh`).
2. **Configurable Thermal / Grid Flexibility Constraints (Mode A Screening):**
   - Coal/thermal minimum technical operating levels (e.g., documented CERC/CEA unit parameters) and ramp rates are **explicitly user/config-driven inputs**—**never** hardcoded to a universal 55% floor.
3. **Financial Transparency:**
   - Distinguish **gross arbitrage / operating value** from **pre-tax operating cash flow**, **depreciation tax shield** (non-cash accounting input to taxable income), **actual cash tax payable**, **investment CAPEX outflows**, and **after-tax net project cash flow**. Gross arbitrage value alone never establishes investment feasibility.

---

## 2. Mathematical Formulation (Deterministic Dispatch Model)

Let discrete intervals $t \in \{0, \dots, T-1\}$ have uniform duration $\Delta t = \text{interval\_minutes} / 60$ (`h`, e.g., $0.25\text{ h}$ for 15-minute blocks or $1.0\text{ h}$ for hourly telemetry). Let $y(t)$ denote the project year corresponding to interval $t$.

### 2.1 Exogenous Inputs & Parameters (With Explicit Units)

| Symbol | Unit | Description | Classification |
|---|---|---|---|
| $G_t \ge 0$ | `MW` | Renewable plant generation available at AC plant bus during interval $t$ | Measured / Scenario Input |
| $L_t^{\text{plant\_aux}} \ge 0$ | `MW` | **Demand:** Plant auxiliary demand (plant HVAC, controls, inverter standby), retained in both BESS and no-BESS baseline (`plant_aux_load_mw`) | Physical / Scenario Input |
| $L_t^{\text{bess\_par}} \ge 0$ | `MW` | **Demand:** BESS-specific parasitic demand (BMS, HVAC/cooling, PCS standby), active only when BESS is present (`bess_parasitic_load_mw`; set to `0` in no-BESS counterfactual) | Physical / Scenario Input |
| $L_t^{\text{aux}} = L_t^{\text{plant\_aux}} + L_t^{\text{bess\_par}} \ge 0$ | `MW` | **Demand Aggregate:** Total interval auxiliary demand (`aux_load_mw`; `0` only if auxiliary loads are explicitly documented as netted prior to $G_t$) | Physical / Scenario Input |
| $P_{\text{rated}}^{\text{chg}}, P_{\text{rated}}^{\text{dis}} > 0$ | `MW` | BESS inverter max charge and discharge AC power ratings | Physical Hardware Limit |
| $R_{\text{chg}}, R_{\text{dis}} > 0$ | `MW/h` | Optional BESS charge/discharge ramp limits | Physical Hardware Limit |
| $E_{\text{usable}, y} > 0$ | `MWh` | Usable storage energy capacity in year $y$ (accounting for calendar + cycle fade) | Physical / Degradation |
| $\eta_c, \eta_d \in (0, 1]$ | `dimensionless` | One-way AC-to-storage charging and storage-to-AC discharging efficiencies | Physical Hardware Limit |
| $\sigma_{\text{self}} \ge 0$ | `1/h` | Self-discharge decay rate per hour ($\sigma_{\text{self}} \Delta t < 1$) | Physical Hardware Limit |
| $\text{SOC}_{\min}, \text{SOC}_{\max}, \text{SOC}_0$ | `dimensionless [0..1]` | Minimum, maximum, and initial SOC fractions ($\text{SOC}_{\min} \le \text{SOC}_0 \le \text{SOC}_{\max}$) | Physical / Warranty Limit |
| $N_{\text{cycles, day}}^{\max}$ | `cycles/day` | Maximum equivalent full cycles (EFC) permitted per day | Physical / Warranty Limit |
| $P_{\text{export}}^{\max}, P_{\text{import}}^{\max} \ge 0$ | `MW` | POI maximum export and import limits (`P_import_max = 0` if import barred) | Grid / Contractual Limit |
| $\alpha_{\text{grid\_chg}} \in \{0, 1\}$ | `boolean` | `0`: Solar/RE-only BESS charging scenario; `1`: Grid-to-BESS charging permitted | Commercial / Regulatory |
| $\alpha_{\text{sim\_io}} \in \{0, 1\}$ | `boolean` | `0`: Simultaneous POI import & export prohibited; `1`: Separate meters permit simultaneous I/O | Grid / Metering Rule |
| $\alpha_{\text{bess\_aux}} \in \{0, 1\}$ | `boolean` | `1`: BESS may discharge to serve $L_t^{\text{aux}}$; `0`: $L_t^{\text{aux}}$ served only by solar/grid | Operating Policy |
| $\pi_t^{\text{sell}}, \pi_t^{\text{buy}}$ | `INR/MWh` | Applicable export tariff/market price and grid import price (incl. wheeling/losses) | Commercial Assumption |
| $c_{\text{var}}$ | `INR/MWh` | Variable O&M / throughput wear cost per MWh charged or discharged | Commercial Assumption |

### 2.2 Decision Variables (per interval $t$)

| Symbol | Domain & Unit | Physical Meaning |
|---|---|---|
| $p_t^{\text{sol\_exp}} \ge 0$ | `MW` | Direct solar/RE generation exported to grid at POI |
| $p_t^{\text{sol\_chg}} \ge 0$ | `MW` | Solar/RE generation routed to charge BESS (AC terminal) |
| $p_t^{\text{sol}\to\text{aux}} \ge 0$ | `MW` | **Supply Allocation:** Renewable power serving auxiliary demand (`solar_to_aux_mw`) |
| $p_t^{\text{curt}} \ge 0$ | `MW` | Curtailed / clipped solar/RE surplus (`curtailed_surplus_mw`) |
| $p_t^{\text{grid\_chg}} \ge 0$ | `MW` | Grid-imported power routed exclusively to charge BESS (`grid_charge_mw`) |
| $p_t^{\text{grid}\to\text{aux}} \ge 0$ | `MW` | **Supply Allocation:** Grid import serving auxiliary demand (`grid_to_aux_mw`) |
| $p_t^{\text{chg}} \ge 0$ | `MW` | Total BESS charging power at AC terminals (`bess_charge_mw`) |
| $p_t^{\text{dis}} \ge 0$ | `MW` | Total BESS discharging power at AC terminals (`bess_discharge_mw`) |
| $p_t^{\text{bess\_exp}} \ge 0$ | `MW` | BESS discharge power exported to grid at POI (`bess_export_mw`) |
| $p_t^{\text{bess}\to\text{aux}} \ge 0$ | `MW` | **Supply Allocation:** BESS discharge serving auxiliary demand (`bess_to_aux_mw`) |
| $p_t^{\text{exp}} \ge 0$ | `MW` | Total power exported across POI |
| $p_t^{\text{imp}} \ge 0$ | `MW` | Total power imported across POI |
| $e_t \ge 0$ | `MWh` | Stored energy in BESS at the **end** of interval $t$ |
| $u_t^{\text{chg}} \in \{0, 1\}$ | `binary` | `1` when BESS is in charging mode; `0` when in discharging mode |
| $u_t^{\text{poi}} \in \{0, 1\}$ | `binary` | `1` when POI is importing; `0` when exporting (enforced when $\alpha_{\text{sim\_io}} = 0$) |

### 2.3 Physical & Contractual Conservation Constraints

1. **Solar / Renewable Generation Conservation (`MW`):**
   $$G_t = p_t^{\text{sol\_exp}} + p_t^{\text{sol\_chg}} + p_t^{\text{sol}\to\text{aux}} + p_t^{\text{curt}}$$
   *(DB columns: `plant_gen_mw = direct_solar_export_mw + solar_charge_mw + solar_to_aux_mw + curtailed_surplus_mw`.)*  
   *Guarantee:* Every MW of renewable generation is strictly accounted for; grid imports ($p_t^{\text{grid\_chg}}, p_t^{\text{grid}\to\text{aux}}$) are excluded from $G_t$ and can never be misclassified as renewable generation or direct solar export.

2. **Auxiliary Demand vs. Supply Allocation Balance (`MW`):**
   $$L_t^{\text{aux}} = L_t^{\text{plant\_aux}} + L_t^{\text{bess\_par}}$$
   $$L_t^{\text{aux}} = p_t^{\text{sol}\to\text{aux}} + p_t^{\text{bess}\to\text{aux}} + p_t^{\text{grid}\to\text{aux}}$$
   $$0 \le p_t^{\text{bess}\to\text{aux}} \le \alpha_{\text{bess\_aux}} \cdot L_t^{\text{aux}}$$
   *(DB columns: `aux_load_mw = plant_aux_load_mw + bess_parasitic_load_mw` and `aux_load_mw = solar_to_aux_mw + bess_to_aux_mw + grid_to_aux_mw`.)*  
   *Guarantee:* Both demand components and all three supply allocations are explicitly tracked without distorting battery SOC or grid export accounting.

3. **BESS Terminal Charging & Discharging Accounting (`MW`):**
   $$p_t^{\text{chg}} = p_t^{\text{sol\_chg}} + p_t^{\text{grid\_chg}}$$
   $$p_t^{\text{dis}} = p_t^{\text{bess\_exp}} + p_t^{\text{bess}\to\text{aux}}$$
   *(DB columns: `bess_charge_mw = solar_charge_mw + grid_charge_mw` and `bess_discharge_mw = bess_export_mw + bess_to_aux_mw`.)*  
   *Guarantee:* Total BESS charge equals solar-sourced plus grid-sourced charging; total BESS discharge goes strictly to POI export or auxiliary supply. Grid-imported power ($p_t^{\text{grid\_chg}}$) **cannot** bypass the BESS to enter $p_t^{\text{exp}}$ directly.

4. **Grid-Charging Operating Scenario Policy (`MW`):**
   $$0 \le p_t^{\text{grid\_chg}} \le \alpha_{\text{grid\_chg}} \cdot \min\!\left(P_{\text{rated}}^{\text{chg}},\, P_{\text{import}}^{\max}\right)$$
   - When $\alpha_{\text{grid\_chg}} = 0$ (**Solar/RE-Only Charging Scenario**), $p_t^{\text{grid\_chg}} = 0$ identically.
   - When $\alpha_{\text{grid\_chg}} = 1$ (**Grid-Charging Permitted Scenario**), grid charging is bounded by both inverter charge rating and POI import limit.

5. **POI Export & Import Accounting and Interconnection Constraints (`MW`):**
   $$p_t^{\text{exp}} = p_t^{\text{sol\_exp}} + p_t^{\text{bess\_exp}}$$
   $$p_t^{\text{imp}} = p_t^{\text{grid\_chg}} + p_t^{\text{grid}\to\text{aux}}$$
   - **Single Net/Bidirectional POI ($\alpha_{\text{sim\_io}} = 0$, default for single-meter interconnections):**
     $$0 \le p_t^{\text{exp}} \le P_{\text{export}}^{\max} \cdot (1 - u_t^{\text{poi}}), \qquad 0 \le p_t^{\text{imp}} \le P_{\text{import}}^{\max} \cdot u_t^{\text{poi}}$$
     Simultaneous import and export in the same interval $t$ are strictly forbidden ($p_t^{\text{exp}} \cdot p_t^{\text{imp}} = 0$).
   - **Separate Export/Import Metering ($\alpha_{\text{sim\_io}} = 1$, configurable):**
     $$0 \le p_t^{\text{exp}} \le P_{\text{export}}^{\max}, \qquad 0 \le p_t^{\text{imp}} \le P_{\text{import}}^{\max}$$

6. **BESS Power Limits & Charge/Discharge Exclusivity (`MW`):**
   $$0 \le p_t^{\text{chg}} \le P_{\text{rated}}^{\text{chg}} \cdot u_t^{\text{chg}}, \qquad 0 \le p_t^{\text{dis}} \le P_{\text{rated}}^{\text{dis}} \cdot (1 - u_t^{\text{chg}})$$
   - **Physical Hardware Basis:** A single AC-coupled bidirectional PCS/inverter cannot simultaneously rectify (charge) and invert (discharge) at its AC terminals. Binary $u_t^{\text{chg}} \in \{0, 1\}$ enforces $p_t^{\text{chg}} \cdot p_t^{\text{dis}} = 0$ across all tariff regimes (including negative-price or zero-price intervals).
   - **LP Relaxation Note:** Only if an explicit LP-only fast sweep is requested *and* $\pi_t^{\text{sell}} \ge 0$, $\pi_t^{\text{buy}} \ge 0$, $\pi_t^{\text{buy}} \ge \pi_t^{\text{sell}} \eta_c \eta_d$, and $\eta_c \eta_d < 1$ across all $t$, can $u_t^{\text{chg}}$ be relaxed cleanly because simultaneous charge-discharge destroys energy at net economic loss; otherwise MILP binary enforcement is mandatory.

7. **Optional Power Ramping Limits (`MW`):**
   $$-R_{\text{chg}} \Delta t \le p_t^{\text{chg}} - p_{t-1}^{\text{chg}} \le R_{\text{chg}} \Delta t, \qquad -R_{\text{dis}} \Delta t \le p_t^{\text{dis}} - p_{t-1}^{\text{dis}} \le R_{\text{dis}} \Delta t$$

8. **State-of-Charge (SOC) Initialization, Recurrence & Energy Limits (`MWh`):**
   - Initial boundary state (`MWh`):
     $$e_{-1} = \text{SOC}_0 \cdot E_{\text{usable}, y(0)}$$
   - Interval energy recurrence ($t = 0, \dots, T-1$):
     $$e_t = (1 - \sigma_{\text{self}} \Delta t)\, e_{t-1} + \eta_c \left(p_t^{\text{sol\_chg}} + p_t^{\text{grid\_chg}}\right) \Delta t - \frac{1}{\eta_d}\, p_t^{\text{dis}} \, \Delta t$$
   - Dimensional check: `[MWh] = [1]*[MWh] + [1]*([MW]+[MW])*[h] - [1]*[MW]*[h] = [MWh]`.
   - **Efficiency Non-Duplication Rule:** $\eta_c$ scales energy entering storage and $1/\eta_d$ scales energy drawn from storage to deliver AC discharge $p_t^{\text{dis}} \Delta t$. Round-trip efficiency $\text{RTE} = \eta_c \cdot \eta_d$ is a **derived summary metric only** and is **never** multiplied again in any constraint or simulator equation.
   - **SOC Operating Window (`MWh`):**
     $$\text{SOC}_{\min} \cdot E_{\text{usable}, y(t)} \le e_t \le \text{SOC}_{\max} \cdot E_{\text{usable}, y(t)}$$
   - Optional terminal boundary (to avoid end-of-horizon battery emptying): $e_{T-1} \ge \text{SOC}_0 \cdot E_{\text{usable}, y(T-1)}$.

9. **Daily Cycle Budget, Multi-Year Degradation & Year-Boundary Transitions:**
   - Equivalent Full Cycles (EFC) per calendar day $d$ (using half-sum of internal storage throughput, explicitly documented):
     $$\sum_{t \in d} \frac{\eta_c \, p_t^{\text{chg}} \Delta t + \left(p_t^{\text{dis}} \Delta t\right)/\eta_d}{2 \, E_{\text{usable}, y(t)}} \le N_{\text{cycles, day}}^{\max}$$
   - **Multi-Year Capacity Fade & Physical Energy Continuity:** Usable capacity updates annually from $E_{\text{usable}, y}$ to $E_{\text{usable}, y+1}$ (`MWh`) via calendar + cycle aging (aligned with `NREL SAM` methodology). At the boundary between the last interval $t^*$ of year $y$ and first interval $t^*+1$ of year $y+1$, **stored energy $e_{t^*}$ (`MWh`) remains physically continuous** (never silently discarded). Because the denominator drops to $E_{\text{usable}, y+1}$, the effective SOC fraction recalculates as $\text{SOC}_{t^*}^{(y+1)} = e_{t^*} / E_{\text{usable}, y+1}$ and the next-year energy ceiling tightens to $\text{SOC}_{\max} \cdot E_{\text{usable}, y+1}$.
   - **Handling Potentially Infeasible Year-Boundary Transitions:** If $e_{t^*} > \text{SOC}_{\max} \cdot E_{\text{usable}, y+1}$ were reached, a naive fixed boundary would violate the year-$y+1$ upper bound. FlexGrid prevents silent infeasibility or unlogged energy loss by:
     1. *Coupled multi-year MILP:* enforcing $\text{SOC}_{\min} E_{\text{usable}, y+1} \le e_{t^*} \le \text{SOC}_{\max} E_{\text{usable}, y+1}$ at the boundary step $t^*$ so the optimizer pre-discharges cleanly before year-end; or
     2. *Sequential annual optimization:* enforcing $e_{t^*} \le \text{SOC}_{\max} \cdot E_{\text{usable}, y+1}$ as year $y$'s terminal ceiling (or, in pure deterministic replay of an external schedule, applying a documented preventive pre-boundary discharge / explicitly logged capacity-derate curtailment event).
   - **Capacity Augmentation:** If scheduled augmentation occurs at the start of year $y_{\text{aug}}$, $E_{\text{usable}, y_{\text{aug}}}$ increases explicitly by $\Delta E_{\text{aug}}$ (`MWh`) with zero discontinuity in stored $e_{t^*}$, and the augmentation CAPEX outflow is recorded in year $y_{\text{aug}}$ project cash flows.

### 2.4 Objective Function & Physically Feasible No-BESS Reference Baseline (`INR`)

**BESS Case Objective Function:**
$$\max \sum_{t=0}^{T-1} \left[ \pi_t^{\text{sell}} \, p_t^{\text{exp}} - \pi_t^{\text{buy}} \, p_t^{\text{imp}} - c_{\text{var}} \left(p_t^{\text{chg}} + p_t^{\text{dis}}\right) \right] \Delta t$$

**No-BESS Reference Counterfactual Dispatch (Physically Feasible Baseline):**  
To avoid mathematically invalid negative exports when $G_t < L_t^{\text{plant\_aux}}$, the baseline evaluates the exact same plant with BESS disabled ($P_{\text{rated}}^{\text{chg}} = P_{\text{rated}}^{\text{dis}} = E_{\text{nom}} = 0 \implies p_t^{\text{chg}} = p_t^{\text{dis}} = p_t^{\text{sol\_chg}} = p_t^{\text{grid\_chg}} = p_t^{\text{bess\_exp}} = p_t^{\text{bess}\to\text{aux}} = 0$), setting BESS-specific parasitic demand to zero ($L_t^{\text{bess\_par}} = 0 \implies L_t^{\text{aux, no-BESS}} = L_t^{\text{plant\_aux}} \ge 0$), while retaining identical $G_t$, tariffs ($\pi_t^{\text{sell}}, \pi_t^{\text{buy}}$), POI limits ($P_{\text{export}}^{\max}, P_{\text{import}}^{\max}$), and metering policy ($\alpha_{\text{sim\_io}}$):

- **Single Net/Bidirectional POI ($\alpha_{\text{sim\_io}} = 0$, no simultaneous import & export):**
  - *Surplus / Self-Sufficient Intervals ($G_t \ge L_t^{\text{plant\_aux}}$):*
    $$p_{t,0}^{\text{sol}\to\text{aux}} = L_t^{\text{plant\_aux}}, \quad p_{t,0}^{\text{exp}} = \min\!\left(G_t - L_t^{\text{plant\_aux}},\, P_{\text{export}}^{\max}\right) \ge 0, \quad p_{t,0}^{\text{curt}} = \max\!\left(G_t - L_t^{\text{plant\_aux}} - P_{\text{export}}^{\max},\, 0\right) \ge 0, \quad p_{t,0}^{\text{imp}} = 0$$
  - *Deficit Intervals ($G_t < L_t^{\text{plant\_aux}}$, e.g., nighttime):*
    $$p_{t,0}^{\text{sol}\to\text{aux}} = G_t, \quad p_{t,0}^{\text{exp}} = 0, \quad p_{t,0}^{\text{curt}} = 0, \quad p_{t,0}^{\text{imp}} = p_{t,0}^{\text{grid}\to\text{aux}} = L_t^{\text{plant\_aux}} - G_t > 0$$
    *(Requires $L_t^{\text{plant\_aux}} - G_t \le P_{\text{import}}^{\max}$; if exceeded, the scenario flags an infeasible baseline POI import limit rather than fabricating negative export.)*
- **Separate Export/Import Metering ($\alpha_{\text{sim\_io}} = 1$, configurable):** Under net-self-consumption ($\pi_t^{\text{buy}} \ge \pi_t^{\text{sell}}$), solar serves $L_t^{\text{plant\_aux}}$ first as above; under mandatory gross export metering (where all auxiliary demand is imported separately), $p_{t,0}^{\text{exp}} = \min(G_t, P_{\text{export}}^{\max}) \ge 0$, $p_{t,0}^{\text{imp}} = p_{t,0}^{\text{grid}\to\text{aux}} = L_t^{\text{plant\_aux}} \le P_{\text{import}}^{\max}$, and $p_{t,0}^{\text{curt}} = \max(G_t - P_{\text{export}}^{\max}, 0) \ge 0$.

**Consistent Operating Margin, Tax Shield & After-Tax Cash-Flow Decomposition (`INR`):**
- **No-BESS Baseline Operating Margin (Year $y$):** $M_{\text{no-BESS}, y} = \sum_{t \in y} \left( \pi_t^{\text{sell}} p_{t,0}^{\text{exp}} - \pi_t^{\text{buy}} p_{t,0}^{\text{imp}} \right) \Delta t$
- **BESS Gross Operating Margin (Year $y$, before $c_{\text{var}}$):** $M_{\text{BESS, gross}, y} = \sum_{t \in y} \left( \pi_t^{\text{sell}} p_t^{\text{exp}} - \pi_t^{\text{buy}} p_t^{\text{imp}} \right) \Delta t$
- **Incremental Gross Arbitrage / Operating Value:** $\Delta M_{\text{gross}, y} = M_{\text{BESS, gross}, y} - M_{\text{no-BESS}, y}$
- **Variable Cycling / Operating Costs:** $C_{\text{var}, y} = \sum_{t \in y} c_{\text{var}} (p_t^{\text{chg}} + p_t^{\text{dis}}) \Delta t$
- **Pre-Tax Operating Cash Flow (EBITDA-equivalent incremental cash flow):**
  $$\text{OCF}_{\text{pre-tax}, y} = \Delta M_{\text{gross}, y} - C_{\text{var}, y} - \text{Fixed OPEX}_y - \text{Insurance}_y + \text{Contracted Capacity Revenue}_y$$
- **Depreciation, Tax Shield & Cash Tax Payable (Non-Cash Treatment):** Eligible depreciation $D_y$ (computed strictly from user-configured, source-backed accounting rules—never invented Indian tax rates) is a **non-cash accounting expense**, so it is **not** subtracted as a cash payment. Instead, $D_y$ reduces taxable income $\text{TI}_y = \text{OCF}_{\text{pre-tax}, y} - D_y$, generating a **depreciation tax shield** when positive operating earnings exist. Actual cash tax payable in year $y$ is:
  $$\text{Tax}_y = \max\!\left(0,\, \tau_y \cdot (\text{OCF}_{\text{pre-tax}, y} - D_y)\right)$$
  *(Limitation: **Tax-loss carry-forward is not modeled in the baseline deterministic calculator**; if $\text{TI}_y < 0$ in year $y$, $\text{Tax}_y = 0$ without carrying losses forward to year $y+1$, unless explicitly added as a configurable extension.)*
- **After-Tax Net Project Cash Flow (Used for NPV, IRR & Payback):**
  $$\text{NCF}_0 = -\text{CAPEX}_{\text{initial}}, \qquad \text{NCF}_y = \text{OCF}_{\text{pre-tax}, y} - \text{Tax}_y - \text{CAPEX}_{\text{aug}, y} \quad (y = 1, \dots, N)$$
  Initial CAPEX ($\text{NCF}_0$) and scheduled augmentation CAPEX ($\text{CAPEX}_{\text{aug}, y}$) are actual investment cash outflows; $D_y$ enters only via $\text{Tax}_y$. **Gross arbitrage value ($\Delta M_{\text{gross}, y}$) alone must never be treated as investment feasibility.**

### 2.5 Sizing Sweep, Physics Replay & Persistence Alignment
1. **Dispatch Optimization:** Solve optimal 15-min/hourly dispatch over representative or full annual profiles for candidate $(P_{\text{rated}}, E_{\text{nom}})$ combinations (e.g., 1h, 2h, 4h, 6h durations).
2. **Deterministic Simulator Verification:** Replay the optimal dispatch schedule through an independent pure-Python deterministic simulator (`simulate_bess_dispatch`) that enforces exact SOC recurrence, power/POI limits, zero simultaneous charge/discharge, and multi-year degradation fade (`NREL SAM` reference check).
3. **Persistence (`dispatch_interval`):** Persist all interval demand and supply flows—demand fields (`plant_aux_load_mw`, `bess_parasitic_load_mw`, `aux_load_mw`), supply allocation fields (`solar_to_aux_mw`, `bess_to_aux_mw`, `grid_to_aux_mw`), and power/SOC/tariff fields (`direct_solar_export_mw`, `solar_charge_mw`, `grid_charge_mw`, `bess_charge_mw`, `bess_discharge_mw`, `bess_export_mw`, `grid_export_mw`, `grid_import_mw`, `curtailed_surplus_mw`, `soc_end_mwh`, `losses_mwh`)—with `UNIQUE (battery_configuration_id, interval_start_utc)` and DB conservation checks.
4. **Financial Roll-Up:** Compute initial & augmentation CAPEX, fixed/variable OPEX, no-BESS baseline margin vs. BESS gross/pre-tax operating margin, depreciation tax shield & cash tax payable, after-tax net cash flows $\text{NCF}_y$, NPV, IRR, LCOS, and simple/discounted payback.

---

## 3. Optimization Solver Evaluation: OR-Tools vs. Pyomo vs. SciPy

> **M0 Policy:** Zero solver packages are installed during M0. All solver choices below remain candidates pending actual environment verification and M6 benchmarking on 8,760-step (hourly) and 35,040-step (15-min) schedules.

### 3.1 Clear Distinction of Solver Interfaces & Backends

| Library / Interface | Role | Supported & Bundled Solvers (Reality Check) | Key Trade-Offs for FlexGrid (35k+ intervals) |
|---|---|---|---|
| **A. OR-Tools `MPSolver` (`pywraplp`)** *(Candidate Interface)* | Classic OR-Tools linear/MILP wrapper | Typically bundles **`GLOP`** (LP), **`PDLP`** (LP), **`CBC`** (MILP), and **`SCIP`** (MILP, verify commercial licensing) in standard PyPI `ortools` distributions. **`HiGHS` is NOT a standard `MPSolver` backend** and must not be assumed present there. | Mature C++ wrapper with low overhead; Apache 2.0 core licence (`CBC` EPL, `SCIP` Apache 2.0 in recent versions—verify exact wheel build in M6). |
| **B. OR-Tools `MathOpt` (`math_opt`)** *(Candidate Interface)* | Newer unified OR-Tools modeling interface | Official OR-Tools documentation lists **`HiGHS`** as a `MathOpt`-supported solver (alongside `GLOP`, `PDLP`, `CP-SAT`, `GLPK`, `GSCIP`), **but bundling/availability is NOT guaranteed across every PyPI wheel, OS, or target distribution** and depends on build flags and dependencies. | Modern unified modeling API; requires verifying in the target M6 Python environment whether `HiGHS` or `GSCIP`/`CBC` is actually compiled and active. |
| **C. OR-Tools `CP-SAT` (`cp_model`)** | Constraint programming / integer SAT solver | Always bundled in standard PyPI `ortools`. Operates over integer variables (requiring fixed-point scaling of `MW`/`MWh`). | Strong for discrete/scheduling logic, but continuous LP/MILP dispatch (`MathOpt`/`MPSolver` or SciPy) is more natural without scaling errors. |
| **D. SciPy `scipy.optimize.milp` / `linprog`** *(Benchmark & Fallback)* | Vectorized LP/MILP numerical interface | Uses the **`HiGHS`** C++ solver bundled directly inside SciPy (`>= 1.9`, BSD-3-Clause), requiring zero extra solver installations. | Fast vectorized `scipy.sparse` solve speed via `HiGHS`; matrix-index assembly (`A_ub`, `A_eq`) is harder to audit than named-variable builders. |
| **E. Pyomo (`pyomo`)** *(Optional AML Alternative)* | Algebraic Modeling Language (AML) only | **Bundles zero solvers.** Requires separately installing external solver dependencies (`highspy`, `cbc`, `glpk`, etc.). | Expressive algebraic syntax; slower Python-loop model construction on 35,040-step schedules and heavier dependency management. |

### 3.2 Milestone 0 Recommendation (Subject to M6 Environment Verification & Benchmarking)
1. **Primary Candidate:** Keep **Google OR-Tools (`ortools`)** as the proposed primary candidate behind an abstract `DispatchOptimizer` interface, verifying in M6 which solver backends (`MathOpt` + `HiGHS`/`GSCIP` vs. `MPSolver` + `CBC`/`SCIP`) are actually compiled and licensed in the target environment.
2. **Empirical Benchmark & Fallback:** Implement a parallel **`scipy.optimize.milp` (`HiGHS`)** adapter behind `DispatchOptimizer` in M6 so solve time, optimality gap, and memory footprint are benchmarked on real 8,760-step and 35,040-step schedules before locking a production default. Do **not** install any solver packages during M0.

---

## 4. Financial Feasibility Model (INR, Assumption-Exposed)

Every financial calculation reads from an immutable `scenario_input_snapshot` and returns both gross and net metrics:
- **CAPEX:** Battery energy pack (`INR/kWh`), PCS/inverter & BOS (`INR/kW`), grid interconnection/EPC (`INR`), plus optional year-$k$ capacity augmentation cost.
- **OPEX:** Annual fixed O&M (`INR/MW-year` or `% of CAPEX`), variable cycling/O&M (`INR/MWh`), insurance, and grid import/wheeling charges where applicable.
- **Revenue / Savings Streams (explicitly itemized):**
  - Direct solar export revenue (`INR`)
  - BESS shifted export / arbitrage revenue (`INR`)
  - Clipped / surplus energy recovery value (`INR`)
  - Optional contracted capacity / FDRE availability payment (`INR/MW-month`, if configured)
- **Outputs (Gross vs. After-Tax Net Separated):**
  - `annual_gross_arbitrage_inr` (incremental dispatch spread / shifted operating value before fixed/variable OPEX, CAPEX, augmentation, and cash taxes)
  - `annual_net_cash_flow_inr[1..N]` (after-tax net cash flow = pre-tax operating cash flow minus cash tax payable—where configurable non-cash depreciation lowers taxable income via a tax shield rather than being subtracted as cash—minus augmentation CAPEX in applicable years; tax-loss carry-forward omitted unless explicitly configured)
  - `npv_inr`, `irr_pct`, `lcos_inr_per_mwh`, `simple_payback_years`, `discounted_payback_years` (derived strictly from `NCF_0..N`, never from gross arbitrage alone)

# Testing Strategy — FlexGrid India

**Status:** M0 approved; test suites will be built and executed progressively in M2–M9.  
**Related:** [SRS](../product/SRS.md) | [ML Strategy](../ml/ml-strategy.md) | [BESS Optimization](../optimization/bess-and-financial-optimization.md)

---

## 1. Testing Pyramid & Coverage Philosophy

FlexGrid India verifies correctness from physical conservation laws and data lineage upward through API contracts and end-to-end UI flows. **No test is ever reported as passing unless executed after the final edit.**

| Layer | Tools | Scope & Critical Assertions |
|---|---|---|
| **1. Ingestion & Parser Unit Tests** | `pytest` | Small distributable fixtures (sample PDF pages, CSV/XLSX snippets) verifying layout extraction, internal report date vs. filename mismatch detection, exponential-backoff retry behavior, lowercase 64-char hex SHA-256 format validation + raw-byte hash recomputation, and all `source_file` lifecycle transitions: **(A) Missing upstream -> file appears** (`missing_upstream` transitions to `missing_upstream_superseded` with `NULL` checksum; new `downloaded` row holds real checksum and supersedes old manifest), **(B) File-bearing -> revised file** (old row becomes `superseded` retaining actual checksum; new row references old row via `supersedes_source_file_id`), **(C) Repeated missing checks** (current `missing_upstream` reused idempotently via `uq_source_file_missing_current` with zero duplicates), and **(D) Future disappearance after previously superseded missing manifest** (new current `missing_upstream` created cleanly alongside historical `missing_upstream_superseded`) |
| **2. Data Quality & Unit/Time Invariants** | `pytest`, `pandas` | UTC conversion preserving `original_timestamp_raw` and `source_timezone`; NASA POWER `time-standard=UTC` enforcement; rejecting mixed `MW`/`MWh` or incompatible irradiance units; strict XOR scope (`region_id` vs. `plant_id`) assertions; duplicate/gap detection |
| **3. ML Chronological & Leakage Tests** | `pytest`, `scikit-learn`, `lightgbm` | Verify `train_end_utc < eval_start_utc`; inject synthetic future spike at `t+1` and assert `t` prediction is invariant; verify baseline comparisons (`Persistence`, `Seasonal`) run cleanly and metrics match horizon |
| **4. BESS Physics & Financial Invariants** | `pytest`, candidate solver (`ortools` / `scipy`) | **Solar conservation** (`plant_gen_mw == direct_solar_export_mw + solar_charge_mw + solar_to_aux_mw + curtailed_surplus_mw`), **aux demand & supply separation** (`aux_load_mw == plant_aux_load_mw + bess_parasitic_load_mw == solar_to_aux_mw + bess_to_aux_mw + grid_to_aux_mw`), **BESS discharge & POI balance** (`bess_discharge_mw == bess_export_mw + bess_to_aux_mw`, `grid_import_mw == grid_charge_mw + grid_to_aux_mw`, `grid_export_mw == direct_solar_export_mw + bess_export_mw`), **grid charge increases SOC** without bypassing BESS to export, **no-BESS baseline** disables `bess_parasitic_load_mw` and all battery flows with `grid_export_mw >= 0`, **SOC recurrence** within `[SOC_min, SOC_max]` with **multi-year degradation energy continuity**, **no simultaneous charge/discharge**, **no simultaneous POI import/export when disallowed**, **one-way efficiencies applied once (never double-applying RTE)**, **zero negative stored energy**, and **exact reproduction of tax shield, cash tax payable, after-tax net cash flow, NPV/IRR/LCOS/payback from `scenario_input_snapshot`** |
| **5. Backend API & Auth/Tenant Tests** | `pytest`, `httpx` TestClient, ephemeral Postgres | Schema/unit `422` errors, `401/403` cross-organization isolation checks, async optimization job lifecycle (`202 -> complete`), evidence classification tags (`measured | calculated | estimated | simulated`), and structured error envelopes |
| **6. AI Copilot Grounding Tests** | `pytest` + mock/live eval harness | Verify numerical questions invoke allow-listed tools, tool arguments bind `organization_id` server-side, missing inputs trigger honest explanations rather than fabricated values |
| **7. Frontend & E2E Tests** | Vitest / React Testing Library, Playwright | Scenario creation, CSV upload/column-mapping error states, Mode A curtailment vs. `TRAS-Down` separation, epistemic badges rendering, keyboard accessibility, and responsive viewports |
| **8. Security & Hygiene Gates** | `ruff`, `mypy`, `pip-audit`, `npm audit`, link checker | Linting, static type checking, dependency vulnerability scans, and secret-free Git verification |

---

## 2. CI Execution Gates (GitHub Actions)

1. **Every Pull Request:** Lint (`ruff`, ESLint), typecheck (`mypy`, `tsc --noEmit`), fast unit + physics + leakage + API contract suites against a containerized PostgreSQL service.
2. **Release / Pre-Deployment Gate:** Full integration suite, migration up/down test (`alembic upgrade head`), dependency security scans, and Docker image build verification.

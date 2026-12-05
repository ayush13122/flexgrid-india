# ADR-003: BESS Dispatch & Sizing Optimization Solver Selection

- **Date:** 2026-12-04 (Revised in M0.2)
- **Status:** Proposed Candidate (M0.2 Corrected; subject to target environment verification & M6 benchmarking)

## Context
Mode B requires solving 1-year BESS dispatch over hourly (`8,760` intervals) or 15-minute (`35,040` intervals) horizons while enforcing solar-vs-grid charging separation, source-split auxiliary load balance, separate one-way charge/discharge efficiencies, SOC bounds, binary charge/discharge exclusivity, configurable simultaneous POI import/export limits, cycle caps, and multi-year degradation boundaries.

## Decision
1. Keep **Google OR-Tools (`ortools`)** as the **proposed primary candidate** behind an abstract `DispatchOptimizer` interface, **subject to target Python environment verification and M6 benchmarking**.
2. Pair any optimizer with a standalone **pure-Python deterministic simulator** (`simulate_bess_dispatch`) that independently verifies conservation laws, SOC recurrence, and multi-year capacity transitions.
3. Implement **`scipy.optimize.milp` (using its built-in `HiGHS` solver)** as a documented benchmark and lightweight fallback behind the same `DispatchOptimizer` interface.
4. Do **not** install solver packages during M0.

## Explicit Solver Interface & Backend Distinctions (M0.2 Audit Correction)
1. **A. OR-Tools `MPSolver` (`ortools.linear_solver.pywraplp`):** Classic linear/MILP wrapper exposing `GLOP` (LP), `PDLP` (LP), `CBC` (MILP), and `SCIP` (MILP, depending on build/licensing). **`HiGHS` is NOT a standard `MPSolver` backend** and must never be documented as one.
2. **B. OR-Tools `MathOpt` (`ortools.math_opt`):** Unified modern OR-Tools modeling interface. Official OR-Tools documentation lists **`HiGHS`** as a `MathOpt`-supported solver (alongside `GLOP`, `PDLP`, `CP-SAT`, `GLPK`, `GSCIP`), **however** whether `HiGHS` is bundled or available in a specific wheel, OS, or target distribution is **not guaranteed** and depends on build flags and package dependencies.
3. **C. OR-Tools `CP-SAT` (`ortools.sat.python.cp_model`):** Constraint programming / integer SAT solver bundled in standard PyPI `ortools`. Operates over integer variables (requiring fixed-point scaling for continuous `MW`/`MWh`), making LP/MILP interfaces (`MathOpt` / `MPSolver` / SciPy) more natural for continuous BESS dispatch.
4. **D. SciPy `scipy.optimize.milp` (`HiGHS`):** Vectorized LP/MILP interface backed directly by the **`HiGHS`** C++ solver bundled inside SciPy (`>= 1.9`, BSD-3-Clause) with no separate solver dependency.
5. **E. Pyomo (`pyomo`):** Algebraic Modeling Language (AML) only; bundles **no** solver and requires separately installing external solver dependencies (`highspy`, `cbc`, `glpk`, etc.).

## Alternatives Considered
1. **Pyomo + External Solver (`highspy`/`cbc`):** Expressive algebraic syntax, but slower Python-loop model construction on 35,040-interval schedules and requires coordinating separate solver binaries in Docker/CI.
2. **SciPy `scipy.optimize.milp` (`HiGHS`) Exclusively:** Fast sparse-matrix solving with `HiGHS`, but sparse `A_ub`/`A_eq` matrix assembly is harder to audit than named-variable builders; retained as M6 benchmark and fallback.

## Consequences
- No unverified claim is made about `HiGHS` availability inside `MPSolver` or across all `ortools` distributions.
- M6 will verify available solver backends in the target environment and benchmark `ortools` (`MathOpt`/`MPSolver`) against `scipy.optimize.milp` (`HiGHS`) on realistic 8,760-step and 35,040-step schedules before locking a production default.
- Deterministic simulator replay guarantees physical conservation regardless of solver choice.

## Evidence / References
- [BESS & Financial Optimization Strategy](../optimization/bess-and-financial-optimization.md)
- [System Architecture](../architecture/system-architecture.md)

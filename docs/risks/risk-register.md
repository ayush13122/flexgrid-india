# Risk and Assumptions Register

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| R-01 | Incomplete curtailment data / changing semantics | High | Preserve categories; audit source tables; no unsupported labels |
| R-02 | Missing, late, revised daily PDFs or date mismatch | High | Manifest, retry, internal date validation, checksums |
| R-03 | Regional and plant-level granularity mismatch | High | Separate product modes; no false joins |
| R-04 | Weather grid does not match plant location | Medium | Store coordinates/grid cell/interpolation |
| R-05 | Timezone and interval alignment error | High | UTC plus source timezone, original timestamp, interval duration |
| R-06 | Market-price data access/reuse limits | High | Verify terms; user-export fallback |
| R-07 | Battery inputs vary by project/vendor | High | Dated configurable assumptions and sensitivity analysis |
| R-08 | Forecast datasets lack curtailment labels | High | Forecast demand/generation separately; require labels for risk model |
| R-09 | Arbitrage infeasible under contract/tariff/grid rules | High | Scenario-only until relevant rules are represented |
| R-10 | Demo mistaken for operational advice | Medium | Clear labels, disclaimers, no dispatch control |
| R-11 | Sensitive plant data leakage | High | Tenant isolation, authorization, secure uploads, retention policy |
| R-12 | Raw data bloats Git history | Medium | Keep data outside Git; document local/object storage |

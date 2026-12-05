# Project Risks & Assumptions Register — FlexGrid India

**Status:** M0 approved; risk register is updated at every subsequent milestone gate.  
**Related:** [Dataset Limitations](../data/dataset-availability-and-limitations.md) | [PRD](../product/PRD.md)

---

## 1. Risk Register

| ID | Risk Description | Likelihood | Impact | Mitigation & Contingency | Trigger / Owner |
|---|---|---|---|---|---|
| **R-01** | **Incomplete curtailment data & shifting table semantics** in Grid-India Daily VRE PDFs (including `TRAS-Down` ambiguity) | High | High | Keep `curtailment_evidence` and `tras_down_record` in separate tables; version PDF layout parsers; quarantine unrecognized layouts instead of guessing columns | Layout drift in M1/M2 audit (Data Engineer) |
| **R-02** | **Missing, late, revised daily PDFs or filename vs. internal-date mismatches** | High | High | Maintain `source_file` missing-report manifest; validate internal report date on page 1; key records by internal date; store SHA-256 checksums for idempotency | Portal gap or date mismatch flag (Data Engineer) |
| **R-03** | **Mendeley dataset (`y58jknpgs8/2`) coverage discrepancy & missing licence** (title says Jun 2025 vs. description Dec 2023; `license` API field `null`) | High | High | Audit actual downloaded workbook(s) and webpage licence in M1 before building downstream pipelines or citing coverage | M1 workbook inspection (Data Engineer / Analyst) |
| **R-04** | **Regional vs. plant-level granularity mismatch** (users misinterpreting regional RE averages as site-specific telemetry) | Medium | High | Enforce DB `CHECK` constraint (`region_id` vs. `plant_id`), separate Mode A and Mode B workflows, and add explicit UI/AI guardrails | Mode B scenario creation (Architect / Frontend) |
| **R-05** | **Timezone & interval alignment errors** (NASA POWER `LST` default vs. `UTC` vs. `IST`, 15-min vs. 60-min blocks) | Medium | High | Enforce `time-standard=UTC` on NASA POWER API; store `interval_start_utc`, `interval_minutes`, `original_timestamp_raw`, and `source_timezone` | Adapter tests in M2–M3 (Data Engineer) |
| **R-06** | **IEX copyright/terms restrictions** (*"All rights reserved"* blocking automated bulk scraping) | High | High | **No unauthorized scraping.** Support user-uploaded IEX CSV exports and configurable tariff presets; add authorized API adapter only if licensed | Source terms check (Owner / Backend) |
| **R-07** | **Weather grid vs. plant coordinate mismatch & reanalysis vs. forecast confusion** | Medium | Medium | Store exact grid `(lat, lon)` alongside plant coordinates; tag `is_reanalysis=true`; forbid marketing reanalysis models as operational day-ahead forecasts | ML & Mode B integration (ML Engineer) |
| **R-08** | **Forecast datasets lack verified curtailment labels** | High | High | Gate ML curtailment modeling behind verified aligned label availability; fall back to deterministic configurable flexibility screening (`simulated`) | M4/M5 label audit (ML Engineer) |
| **R-09** | **BESS vendor/financial inputs vary widely & tariff/grid rules affect arbitrage feasibility** | High | High | Require explicit dated assumptions (`FinancialAssumption`), separate gross arbitrage from net cash flow, and provide sensitivity sweeps | M6 simulator & UI (Energy Analyst) |
| **R-10** | **Demo/illustrative scenarios mistaken for bankable engineering or operational dispatch** | Medium | Medium | Persistent watermarks on illustrative templates, clear disclaimers, and non-control product boundaries | UI & Export review (Product / Frontend) |
| **R-11** | **Sensitive customer plant telemetry leakage across tenants** | Low/Med | High | Strict `organization_id` server-side scoping, Argon2id/JWT RBAC, upload validation, no logging of raw customer CSVs | M7 security tests (Backend) |
| **R-12** | **Raw PDFs/workbooks or secrets bloating or leaking into Git history** | Medium | High | `.gitignore` blocks `data/*`, `.env`, binaries; keep raw artifacts in local/object storage outside Git | Pre-commit / CI checks (All) |

---

## 2. Project Assumptions Register

| ID | Assumption | Impact if Invalid | Verification Milestone |
|---|---|---|---|
| **A-01** | Grid-India Daily VRE PDFs are publicly downloadable via documented portal paths without CAPTCHA/login barriers after SPA rendering | Monthly automated downloader may require manual/assisted download manifest workflow | **M1** |
| **A-02** | At least a subset of Grid-India Daily VRE PDFs contain machine-readable text/tables rather than scanned images | Would require OCR fallback (`tesseract`) or manual transcription for scanned dates | **M1** |
| **A-03** | Mendeley `y58jknpgs8/2` workbook contains valid hourly timestamps, clear units (`MW` or `MWh`), and an acceptable research/non-commercial or open licence | Would need alternative regional dataset (e.g., Grid-India/CEA daily/monthly reports) | **M1** |
| **A-04** | NASA POWER Hourly API (`RE` community) remains free, unauthenticated/rate-limit-tolerant for project coordinate pulls with `time-standard=UTC` | Would fall back to ERA5 or cached historical weather pulls | **M1–M2** |
| **A-05** | Mode B users can export their own plant CSVs (or IEX CSVs) with identifiable timestamp and power/energy columns | Users without data rely on clearly watermarked illustrative scenario templates | **M3 / M6** |
| **A-06** | Candidate `ortools` MILP solver (or `scipy.optimize.milp` `HiGHS` fallback) solves 1-year hourly (8,760 intervals) and 15-min (35,040 intervals) BESS dispatch within interactive/short-async timeouts (`< 30 s`) | May use LP relaxation for sweeps + MILP on top candidates, or rolling weekly windows | **M6** |
| **A-07** | Gemini API supports structured function/tool calling reliably with deterministic Pydantic schemas for FlexGrid's read-only tools | Copilot restricts to pre-computed summary retrieval + citation templates | **M8** |

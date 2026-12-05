# Grounded AI Chatbot Architecture — FlexGrid India

**Status:** Milestone 0 Design Specification (Implementation in M8)  
**Related:** [System Architecture](system-architecture.md) | [Backend API](../api/backend-api-architecture.md) | [Security Plan](../security/security-baseline.md)

---

## 1. Core Mandate: Zero Hallucinated Numbers

Per `AGENTS.md` and PRD FR-14, the FlexGrid India AI Copilot (powered by **Gemini API**) is strictly a **grounded explanation and retrieval layer**—never an independent numerical estimator:

1. **Deterministic Tool Calling for All Numerical Facts:** Whenever a user asks for generation totals, missing-report dates, BESS MW/MWh results, SOC peaks, CAPEX, NPV, IRR, or payback, Gemini **must** invoke an allow-listed read-only backend tool. If no matching record or calculation exists, the assistant must explicitly state what inputs or computations are missing.
2. **RAG Over Approved Documentation & Metadata:** Conceptual questions (e.g., *"Why is TRAS-Down kept separate from curtailment?"*, *"What are the NASA POWER timezone rules?"*) retrieve grounded chunks from FlexGrid's versioned `docs/` corpus and `data_source` metadata.
3. **Mandatory Citation & Classification Footer:** Every quantitative response displays:
   - Source/Scenario identifier (`scenario_id`, `battery_configuration_id`, or `source_file_id`)
   - Output classification (`measured`, `calculated`, `estimated`, `simulated`)
   - Key governing assumptions (e.g., horizon years, discount rate, RTE, tariff source)

---

## 2. Copilot Request Flow

```mermaid
sequenceDiagram
  actor User
  participant UI as Copilot Drawer (Next.js)
  participant API as FastAPI /copilot/query
  participant Auth as Tenant & RBAC Guard
  participant RAG as Approved Docs Index
  participant LLM as Gemini API (Tool Calling)
  participant Tools as Allow-Listed Read-Only Tools

  User->>UI: Ask question (with active region/scenario context)
  UI->>API: POST /api/v1/copilot/query
  API->>Auth: Verify user & organization_id access
  API->>RAG: Retrieve relevant policy/architecture/source chunks
  API->>LLM: Send system prompt + user query + RAG context + tool schemas
  LLM-->>API: Tool call request (e.g., get_scenario_financial_summary)
  API->>Tools: Execute deterministic query/calc scoped to organization_id
  Tools-->>API: Verified JSON result + units + assumptions + classification
  API->>LLM: Return tool output
  LLM-->>API: Grounded natural-language explanation with citations
  API-->>UI: Answer + tool_call_audit + cited IDs
```

---

## 3. Allow-Listed Read-Only Tool Catalog (MVP)

| Tool Name | Underlying Backend Module | Authorization Scope | Purpose |
|---|---|---|---|
| `get_source_coverage_and_manifest` | `sources` | Public Mode A | Check dataset date ranges, licences, and Grid-India missing/mismatched PDF dates |
| `query_regional_energy_summary` | `grid_intel` | Public Mode A | Return deterministic SQL aggregations (demand, solar, wind, completeness %) with units |
| `query_curtailment_and_tras_summary` | `grid_intel` | Public Mode A | Return separate counts/totals for `curtailment_evidence` and `tras_down_record` |
| `get_forecast_model_metrics` | `forecasts` | Public / Analyst | Retrieve `forecast_run` evaluation window, `MAE`/`RMSE`, and baseline comparison |
| `get_scenario_bess_comparison` | `bess` & `finance` | Tenant-scoped (`organization_id`) | Return candidate `(MW, MWh)` configurations, solar vs. grid charging totals, cycles, gross vs. net cash flows, NPV/IRR/payback, and `scenario_input_snapshot_id` |
| `inspect_data_quality_issues` | `sources` / `plants` | Scope-matched | Summarize flagged anomalies (`quality_flag`, missing gaps) for a source file or scenario |

---

## 4. Safety, Prompt-Injection & Refusal Guardrails

1. **No Raw SQL / No Write Tools in MVP:** Gemini never receives database credentials, raw SQL execution tools, or state-mutating endpoints (`DELETE`, `UPDATE`, `POST /optimize`).
2. **Untrusted Upload Isolation:** User-uploaded CSV filenames or notes are treated as data, never system instructions; tool parameters are strictly validated via Pydantic schemas and bound to the authenticated `organization_id` server-side (the LLM cannot override `organization_id`).
3. **Structured Refusal Policy:** When asked to fabricate missing curtailment data, extrapolate plant performance from regional averages, or guarantee investment returns, the system prompt and automated evaluation suite enforce transparent refusal plus explanation of required inputs.
4. **Audit Logging:** Every copilot turn logs `(user_id, organization_id, tool_names_called, cited_entity_ids, latency_ms)`—never logging raw customer CSV payloads or API secrets.

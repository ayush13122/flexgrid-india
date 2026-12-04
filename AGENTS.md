# AGENTS.md — FlexGrid India Engineering Rules

These rules apply to every future agent session and milestone.

## Product truth and scientific integrity
1. Distinguish measured observations, deterministic calculations, ML estimates, and simulations.
2. Potential renewable surplus is not measured curtailment.
3. TRAS-Down dispatch is not synonymous with every form of renewable curtailment.
4. Never infer plant-level values from regional/system aggregates.
5. Never invent missing data, labels, reports, tariffs, prices, operating limits, or metrics.
6. Never hardcode a universal coal minimum operating level such as 55%. Use documented, configurable constraints.
7. Battery analysis must account for MW power, MWh energy, SOC bounds, charge/discharge limits, efficiency, degradation, cycling, export constraints, CAPEX, OPEX, tariffs, and project horizon.
8. Financial outputs must expose assumptions and distinguish gross arbitrage value from net project cash flow.
9. Use chronological time-series splits; prevent future-data leakage.
10. Historical weather/reanalysis must not be described as an operational future forecast.

## Data governance
- Record publisher, source URL, retrieval date, licence/terms, coverage, timezone, units, spatial/temporal granularity, transformations, and quality status.
- Preserve raw source files immutably where permitted; derived data must be reproducible.
- Keep source-specific ingestion separate from canonical transformations.
- Add retries, timeouts, rate limits, checksums, idempotency, and clear logs to ingestion jobs.
- Validate report dates printed inside files; filenames and portal dates may differ.
- Report missing files in an audit manifest. Never fabricate daily records.
- Respect publisher terms, access restrictions, API policies, and attribution requirements.
- Never commit credentials, private customer data, or large raw datasets.

## Software engineering
- Use modular, typed interfaces and explicit configuration.
- Test parsers, validation, business logic, API behavior, and edge cases.
- Use database migrations.
- Validate input at API boundaries.
- Use UTC internally while preserving source timezone and original timestamp.
- Store units explicitly; do not silently coerce incompatible units.
- Keep secrets in environment variables / secret managers. Commit only safe placeholders.
- Do not claim tests passed unless executed.
- Do not push or deploy without explicit user approval.

## AI assistant
- Answer from authorized application data, calculations, and approved documentation.
- Numerical answers must call deterministic platform functions and identify inputs/assumptions.
- If data is unavailable, say what is missing.
- LLMs must not invent engineering constraints or profitability.

## Milestone workflow
- Work only on the currently approved milestone.
- Inspect existing files before editing.
- Start with a plan and stop for review after the milestone.
- End with changed files, decisions, evidence, limitations, exact test commands/results, and next-step proposal.
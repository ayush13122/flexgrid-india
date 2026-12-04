# AGENTS.md — FlexGrid India Engineering Rules

## Scientific integrity
1. Distinguish measured observations, deterministic calculations, ML estimates, and simulations.
2. Potential renewable surplus is not measured curtailment.
3. TRAS-Down dispatch is not synonymous with every form of renewable curtailment.
4. Never infer plant-level values from regional/system aggregates.
5. Never invent missing data, labels, reports, tariffs, prices, operating limits, or metrics.
6. Never hardcode a universal coal minimum operating level such as 55%; use documented configurable constraints.
7. BESS analysis must account for MW, MWh, SOC, charge/discharge limits, efficiency, degradation, cycling, export constraints, CAPEX, OPEX, tariffs, and project horizon.
8. Expose financial assumptions and distinguish gross arbitrage value from net cash flow.
9. Use chronological time-series splits; prevent future-data leakage.
10. Historical weather/reanalysis is not an operational future forecast.

## Data governance
- Record publisher, URL, retrieval date, licence/terms, coverage, timezone, units, spatial/temporal granularity, transformations, and quality.
- Preserve raw files immutably where permitted; derived data must be reproducible.
- Keep source adapters separate from canonical transformations.
- Add retries, timeouts, rate limits, checksums, idempotency, and ingestion logs.
- Validate dates printed inside files; filenames and portal dates may differ.
- Record missing files; never fabricate daily records.
- Respect source terms and attribution.
- Never commit credentials, private customer data, or large raw datasets.

## Engineering
- Use modular typed interfaces and explicit configuration.
- Test parsers, validation, business logic, API behavior, and edge cases.
- Use database migrations and validate API input.
- Store UTC plus original timestamp/timezone; preserve interval duration.
- Store units explicitly; never silently coerce incompatible units.
- Keep secrets in ignored .env files / secret managers.
- Do not claim tests passed unless executed.
- Do not push or deploy without explicit user approval.

## AI assistant
- Answer from authorized app data, calculations, and approved documentation.
- Numerical answers must call deterministic functions and identify inputs/assumptions.
- Explain missing inputs; never invent engineering constraints or profitability.

## Milestone workflow
Work only on the approved milestone. Inspect existing files first. Start with a plan. Stop for review after the milestone. Report changed files, decisions, evidence, limitations, exact test commands/results, and next-step proposal.

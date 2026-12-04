# Software Requirements Specification

## System context
FlexGrid contains a web client, API, ingestion/transformation jobs, PostgreSQL, analytical/ML modules, deterministic BESS simulation/optimization, financial calculations, and a grounded AI assistant.

## User classes
- Demo visitor: explores approved public/demo data.
- Analyst: creates analyses and exports allowed reports.
- Plant developer/operator: uploads and manages private plant scenarios.
- Administrator: manages sources, ingestion, and access.

## Initial domain entities
DataSource, IngestionRun, SourceFile, DataQualityIssue, Region, Plant, EnergyObservation, WeatherObservation, MarketPriceObservation, CurtailmentEvidence, TrasDownRecord, PlantScenario, BatteryConfiguration, DispatchInterval, FinancialAssumption, ForecastRun, Report, User, Organization, Membership.

## Units and time conventions
- Power: MW.
- Energy: MWh.
- Price: INR/MWh unless source explicitly differs.
- Preserve source interval length; 15-minute and hourly data can coexist.
- Store timestamps in UTC plus source timezone and original timestamp.
- Preserve irradiance parameter and source unit (e.g. W/m² vs accumulated energy/area).
- Preserve source units and add documented normalized fields where conversion is valid.
- Missing observations remain missing unless a documented imputation policy applies.

## Reliability and security
- Authenticate and authorize access to private uploads.
- Prevent cross-organization data access.
- Validate file type, size, encoding, and schema.
- Do not log raw uploaded data or secrets.
- Define backup/restore before production-readiness claims.
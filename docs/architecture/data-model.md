# Initial Data Model and ERD

**Status:** Conceptual M0 model. Refine physical schema after M1 audits.

```mermaid
erDiagram
  DATA_SOURCE ||--o{ INGESTION_RUN : feeds
  INGESTION_RUN ||--o{ SOURCE_FILE : retrieves
  SOURCE_FILE ||--o{ QUALITY_ISSUE : has
  REGION ||--o{ ENERGY_OBSERVATION : contains
  PLANT ||--o{ ENERGY_OBSERVATION : records
  REGION ||--o{ WEATHER_OBSERVATION : covers
  REGION ||--o{ MARKET_PRICE_OBSERVATION : applies_to
  SOURCE_FILE ||--o{ CURTAILMENT_EVIDENCE : supports
  SOURCE_FILE ||--o{ TRAS_DOWN_RECORD : supports
  ORGANIZATION ||--o{ PLANT : owns
  PLANT ||--o{ PLANT_SCENARIO : has
  PLANT_SCENARIO ||--o{ BATTERY_CONFIGURATION : evaluates
  BATTERY_CONFIGURATION ||--o{ DISPATCH_INTERVAL : produces

  DATA_SOURCE {
    uuid id PK
    text name
    text publisher
    text source_url
    text licence_status
  }
  INGESTION_RUN {
    uuid id PK
    uuid data_source_id FK
    timestamptz started_at
    timestamptz finished_at
    text status
  }
  SOURCE_FILE {
    uuid id PK
    uuid ingestion_run_id FK
    text source_uri
    text checksum
    date report_date
    text parser_version
  }
  ENERGY_OBSERVATION {
    uuid id PK
    uuid region_id FK
    uuid plant_id FK
    timestamptz interval_start_utc
    numeric value
    text metric
    text unit
  }
  PLANT_SCENARIO {
    uuid id PK
    uuid plant_id FK
    text scenario_name
    jsonb assumptions
  }
```

## Modelling rules
- Curated records remain traceable to source files.
- Distinguish generation, demand, schedules, curtailment evidence, and TRAS-Down.
- Regional aggregates may have null plant_id; never fabricate plant IDs.
- Store interval start and duration; 15-minute and hourly records can coexist.
- Use explicit quality flags and tenant-scope private data.
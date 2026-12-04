# System Architecture

**Status:** Proposed for M0 review.

```mermaid
flowchart TB
  subgraph Sources[External and User Data]
    GI[GRID-INDIA reports and regional data]
    MD[Mendeley hourly dataset]
    CEA[CEA generation reports]
    WX[NASA POWER / ERA5 / forecast API]
    EX[IEX market data subject to terms]
    UP[User plant CSV uploads]
  end
  subgraph Ingestion[Ingestion and Quality]
    SCH[Scheduled or on-demand ingestion]
    RAW[Raw landing and source manifest]
    PARSE[Source-specific parsers]
    QA[Schema, date, unit and quality checks]
    CUR[Curated tables]
  end
  subgraph Core[Application and Intelligence]
    PG[(PostgreSQL)]
    API[FastAPI]
    ANALYTICS[SQL / analytics]
    ML[Forecast and risk models]
    OPT[BESS simulation and optimizer]
    FIN[Financial model]
    RAG[Grounded AI Copilot]
  end
  UI[Next.js application]
  BI[Power BI / exports]
  OBS[Logs, metrics and audit]
  GI --> SCH
  MD --> SCH
  CEA --> SCH
  WX --> SCH
  EX --> SCH
  UP --> RAW
  SCH --> RAW --> PARSE --> QA --> CUR --> PG
  PG --> API
  PG --> ANALYTICS
  API --> ML
  API --> OPT
  OPT --> FIN
  API --> RAG
  API <--> UI
  ANALYTICS --> BI
  SCH --> OBS
  API --> OBS
```

## Principles
- Start with a modular monolith; split services only when justified.
- Isolate source adapters from canonical domain models.
- Store large raw files outside relational rows and Git.
- Separate deterministic simulation/optimization from LLM orchestration.
- Label provenance and evidence category in the UI.
- Use batch ingestion first; streaming is not required for the MVP.

## Layers
1. Source adapters.
2. Raw landing, checksums, metadata.
3. Source-specific parsing.
4. Quality validation.
5. Canonical storage.
6. SQL analytics.
7. ML forecasting/risk.
8. BESS simulation/optimization.
9. FastAPI.
10. Next.js frontend.

## Trust boundaries
Validate all third-party data. Treat plant uploads as sensitive. Use secret environment variables. Restrict AI tools to authorized, allow-listed read-only operations in the MVP. LLM output cannot override physics or verified calculations.

## Deployment evolution
Local services first; then hosted frontend, containerized API, managed PostgreSQL, scheduled ingestion, secrets, backups, monitoring, and restore tests.
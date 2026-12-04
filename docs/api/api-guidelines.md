# API Guidelines

- Use versioned routes, initially /api/v1.
- Define typed request/response models with explicit units and validation.
- Return structured errors and paginate collections.
- Include request IDs and ingestion/scenario IDs for traceability.
- Publish OpenAPI documentation.
- Numerical endpoints must classify output as measured, calculated, estimated, or simulated.
- Engineering/financial outputs must include assumptions and input-data identifiers.
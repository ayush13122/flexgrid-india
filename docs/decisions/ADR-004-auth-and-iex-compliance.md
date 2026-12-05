# ADR-004: Multi-Tenant Authentication & Compliant Market Data Ingestion

- **Date:** 2026-12-04
- **Status:** Accepted (M0 Baseline)

## Context
Two key governance decisions were finalized in M0:
1. IEX RTM Market Snapshot pages carry an explicit *"All rights reserved. Only correct quotation with attribution is permitted."* notice.
2. FlexGrid India requires secure, maintainable multi-tenant authentication (`organization` / `membership` / `app_user`) for Mode B private plant telemetry.

## Decision
1. **IEX Data Compliance:** Prohibit unauthorized bulk scraping of IEX portals. Support **user-uploaded IEX CSV exports** (with attribution metadata) and configurable tariff presets as the primary MVP path, alongside an adapter interface reserved for officially authorized feeds.
2. **Authentication:** Implement **FastAPI native authentication (Argon2id + short-lived JWT access tokens + HttpOnly refresh cookies + PostgreSQL RBAC)** in M7 behind an OIDC-compatible `AuthProvider` abstraction so managed IdPs (e.g., Auth0/Clerk/Entra) can be integrated later if enterprise SSO is required.

## Alternatives Considered
- **Automated HTML scraping of IEX:** Rejected due to publisher copyright terms and legal/ethical compliance rules.
- **Managed SaaS Auth or NextAuth-only in MVP:** Deferred to avoid split session state or external SaaS dependencies in local/CI testing.

## Consequences
- Clean legal/terms posture for IEX market scenarios.
- Zero-dependency local/CI auth testing with complete tenant-isolation coverage in Pytest.

## Evidence / References
- [Dataset Availability & Limitations](../data/dataset-availability-and-limitations.md)
- [Security, Authentication & Secrets Plan](../security/security-baseline.md)

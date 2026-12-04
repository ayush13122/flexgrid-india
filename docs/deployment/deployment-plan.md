# Deployment Plan

## Development
- Local PostgreSQL through Docker Compose.
- FastAPI local service.
- Next.js development server.
- Local data storage outside Git.
- Local-only .env secrets.

## Portfolio deployment (later milestone)
- Containerized API.
- Managed PostgreSQL with backups.
- Hosted Next.js frontend.
- Scheduled ingestion worker with logs and retries.
- Environment-specific secrets, health checks, and monitoring.

## Release gates
- CI tests pass.
- No secrets or large datasets committed.
- Migrations tested.
- Setup instructions verified.
- Demo/synthetic data labelled.
- Security and restore limitations documented.
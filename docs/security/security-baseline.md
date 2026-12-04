# Security Baseline

- Never commit API keys, passwords, tokens, private keys, or customer files.
- Use ignored local .env files and hosted secret managers.
- Validate upload extensions, MIME, size, encoding, and schema.
- Treat PDFs, spreadsheets, and uploads as untrusted input.
- Enforce authentication and organization-level authorization for private plant data.
- Do not log raw uploads or secrets.
- Restrict initial AI tools to authenticated, allow-listed, read-only operations.
- Avoid exposing stack traces or internal configuration in API responses.
- Run dependency/security scans before public deployment.
# Security, Authentication & Secrets Management Plan — FlexGrid India

**Status:** M0 approved; security enforcement implementation remains scheduled for M7.  
**Related:** [SRS](../product/SRS.md) | [Backend API](../api/backend-api-architecture.md) | [Database Schema](../architecture/database-schema.md)

---

## 1. Authentication & Multi-Tenant Authorization Evaluation

Per Milestone 0 requirements, we evaluate authentication options for FlexGrid India's eventual multi-tenant SaaS (`organization` -> `membership` -> `app_user` with roles `admin`, `developer`, `analyst`, `viewer`):

| Option | Strengths | Trade-Offs | SaaS Maintainability |
|---|---|---|---|
| **Option A: FastAPI Native Auth (Argon2id + Short-Lived JWT Access + HttpOnly Refresh Cookies + PostgreSQL RBAC)** | Zero external vendor lock-in; works identically offline in local Docker and cloud; single source of truth for `organization_id` and `role` in PostgreSQL; minimal cost | Requires implementing password reset, email verification, and token rotation cleanly in M7 | **High** (self-contained, auditable, portfolio-grade backend evidence) |
| **Option B: Auth.js / NextAuth (Frontend-Centric Sessions)** | Fast OAuth social login in Next.js | Splits auth state between Next.js and FastAPI; backend still needs JWT verification and org-membership sync | **Medium** (adds cross-service session bridging) |
| **Option C: Managed IdP (Clerk / Auth0 / Cognito)** | Turnkey MFA, SSO, and UI widgets | Vendor cost at scale, external SaaS dependency for local/CI tests, webhook sync complexity for `membership` rows | **Medium-High** (good for enterprise SSO later, overkill for M1–M8) |

### Recommendation
- **Primary MVP & Multi-Tenant Foundation (M7):** Adopt **Option A (FastAPI Native Auth with Argon2id password hashing, short-lived JWT access tokens + HttpOnly `SameSite=Lax` refresh cookies, and PostgreSQL RBAC)** behind an abstract `AuthProvider` dependency (`get_current_user`, `require_org_role(...)`).
- **Future Enterprise Extension:** Keep the `app_user` / `membership` schema OIDC-compatible (`external_subject_id` optional) so OAuth2/OIDC SSO (Google/Microsoft Entra via Auth0/Clerk/Cognito) can be layered cleanly in post-MVP without rewriting tenant authorization checks.

---

## 2. Tenant Isolation & RBAC Enforcement

1. **Server-Side Org Scoping:** Every private Mode B endpoint (`plants`, `scenarios`, `uploads`, `optimize`, `reports`, and tenant-scoped AI copilot tools) extracts `organization_id` from verified membership context and filters every SQL query by `organization_id`.
2. **Default-Deny Authorization:** Unauthenticated users can access only explicitly public Mode A endpoints (`/health/*`, `/grid/*` public regional summaries, `/sources`).
3. **AI Copilot Boundary:** The `organization_id` passed to Gemini tool calls is injected exclusively by the authenticated FastAPI dependency—never accepted from LLM arguments or raw prompt text.

---

## 3. Secrets Management Plan

| Environment | Secret Storage Mechanism | Rules |
|---|---|---|
| **Local Development** | Ignored `.env` file copied from [`.env.example`](../../.env.example) | `.gitignore` blocks `.env`, `.env.*`, `*.pem`, `*.key`; pre-commit secret scan recommended |
| **CI (GitHub Actions)** | GitHub Encrypted Repository/Environment Secrets | Never echo secrets in logs; tests use ephemeral local Postgres credentials |
| **Cloud Staging / Prod** | Cloud Secret Manager (e.g., AWS Secrets Manager / GCP Secret Manager / Render/Fly secrets) | Separate keys per environment; periodic rotation for `JWT_SECRET_KEY`, `DATABASE_URL`, and `GEMINI_API_KEY` |

- **Prohibited:** Never commit API keys, DB passwords, private customer files, or large raw datasets to Git.

---

## 4. Untrusted Input & File-Handling Hardening

1. **PDFs & Spreadsheets (Grid-India, CEA, Mendeley, User Uploads):**
   - Treat every downloaded PDF, `.xlsx`, and `.csv` as untrusted input.
   - Enforce maximum file sizes (e.g., `<= 25 MB` for user CSV/XLSX uploads), strict extension + magic-byte/MIME validation, and UTF-8/declared encoding validation.
   - Parse `.xlsx` with `openpyxl(..., read_only=True, data_only=True)` without macro execution (`xlsm` rejected); parse PDFs inside isolated worker processes with per-file timeouts.
   - Neutralize CSV formula injection (`=`, `+`, `-`, `@` prefixes) when generating downloadable CSV exports.
2. **API & Network Defenses:**
   - Strict Pydantic v2 input validation (`422` on invalid units/types).
   - Rate limiting on auth and AI copilot routes; CORS restricted to configured frontend origins.
   - Never expose raw stack traces, SQL errors, or internal file paths in HTTP responses.
3. **Pre-Deployment Security Gates:**
   - Run Python dependency vulnerability audit (`pip-audit`), Node `npm audit`, and static secret scanning before public deployment.

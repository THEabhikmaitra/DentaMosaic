# API Design — DentaMosaic

## Principle

API-ready architecture. The initial implementation uses Next.js Server Actions and API routes within a modular monolith. Public APIs are explicitly out of scope for the MVP (see PROJECT_CHARTER.md), but internal routes are designed with clear contracts so they can be exposed externally later if required.

## Route categories

| Category | Access | Example routes |
|----------|--------|----------------|
| Public | No authentication | `GET /articles`, `GET /articles/[slug]`, `GET /categories`, `GET /directory` |
| Authenticated | Registered user | `POST /contributor-applications`, `GET /me` |
| Contributor | Contributor role+ | `POST /articles`, `GET /my-submissions` |
| Verified Professional | Verified role+ | `POST /articles/clinical` |
| Clinical Reviewer | Reviewer role+ | `POST /clinical-reviews/[id]` |
| Editorial Admin | Editorial role+ | `POST /editorial-reviews/[id]`, `POST /articles/[id]/publish` |
| Platform Admin | Admin role+ | `GET /admin/users`, `GET /admin/audit-logs` |

## Design guidelines

- All mutations use server-side authorization checks.
- Input validated with Zod schemas at the route boundary.
- Responses use consistent JSON structure: `{ data, error, meta }`.
- Errors return generic messages to clients; details logged server-side.
- No patient health information (PHI) in any API response.
- Full-text search via PostgreSQL (`tsvector`) exposed through `GET /articles?search=`.

## Versioning

No public API versioning in the pilot. Internal route contracts may evolve freely before the first public release.
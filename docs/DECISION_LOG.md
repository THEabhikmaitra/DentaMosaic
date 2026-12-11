# Decision Log — DentaMosaic

## Decisions to be made (require human approval)

| ID | Decision | Options | Status | Notes |
|----|----------|---------|--------|-------|
| D-01 | ORM selection | Prisma vs Drizzle | Pending | Prisma recommended for mature migrations and relationship modeling |
| D-02 | Authentication provider | NextAuth.js vs Clerk vs other | Pending | Must support secure sessions, role enforcement, MFA |
| D-03 | Hosting provider | Vercel vs self-hosted VPS | Pending | Free tier preferred for pilot |
| D-04 | Database provider | Neon / Supabase / Railway vs self-hosted PostgreSQL | Pending | Free tier PostgreSQL |
| D-05 | Open-source license | MIT / Apache-2.0 / AGPL | Pending | To be selected before public release |
| D-06 | Public GitHub repository | Yes / No | Pending | User has requested public push — needs approval |
| D-07 | Rich text editor for articles | TBD | Pending | Must support sanitized output |
| D-08 | Search implementation | PostgreSQL full-text (pilot) | Approved | No Elasticsearch unless demonstrated need |

## Decisions made

| ID | Decision | Decision | Rationale |
|----|----------|----------|-----------|
| D-08 | Search | PostgreSQL full-text search | Avoids Elasticsearch/Redis; sufficient for pilot |

## Open questions

- What is the expected contributor volume for the pilot?
- Will professional verification be handled in-house or via a third-party service?
- What is the target launch date for the restricted pilot?
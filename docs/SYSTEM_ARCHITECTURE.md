# System Architecture — DentaMosaic

## 1. Architecture style

**Modular monolith** — a single deployable application with clear internal module boundaries. Avoids premature microservices. Designed to be API-ready so internal modules can be extracted into services later if demonstrated need arises.

## 2. Recommended stack

| Layer | Technology | Justification |
|-------|-----------|---------------|
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui | React ecosystem, server-side rendering for SEO and accessibility, strong TypeScript support, accessible component primitives |
| Backend | Next.js server-side application (API routes + Server Actions) | Keeps the monolith simple; no separate backend service needed for the pilot |
| Database | PostgreSQL | Relational integrity for a knowledge model; open-source; full-text search sufficient for pilot |
| ORM | Prisma (recommended over Drizzle) | Mature migrations, strong TypeScript generation, rich ecosystem, good relationship modeling; Drizzle is a valid alternative if the team prefers a SQL-like API |
| Authentication | NextAuth.js (Auth.js) or a maintained equivalent | Maintained, secure sessions, role enforcement, MFA support via provider; never implement custom crypto or auth |
| Search | PostgreSQL full-text search | No Elasticsearch/Redis unless a demonstrated requirement justifies it |
| Testing | Vitest (unit), Playwright (E2E) | Fast, modern, TypeScript-native |
| Code quality | ESLint, TypeScript strict mode, dependency/secret scanning | Standard tooling, no unnecessary paid dependencies |
| Styling | Tailwind CSS | Utility-first, accessible, no runtime overhead |

## 3. Module boundaries

```
public/           — Public pages (homepage, about, categories, articles, directory)
editorial/        — Editorial screening, publishing, revision history
clinical/         — Clinical review workflow
contributor/      — Contributor application and article submission
professional/     — Verified professional profiles and directory
admin/            — Administrative dashboard, user management, audit logs
auth/             — Authentication, sessions, role enforcement
shared/           — Database client, UI primitives, validation schemas, logging
```

## 4. Separation of concerns

- **Public content** (articles, categories, profiles) is readable by all.
- **Administrative data** (user credentials, verification records, audit logs, contributor applications) is access-controlled and never exposed to the public.

## 5. Infrastructure (pilot, free/open-source tier)

- Hosting: Vercel (free tier) or self-hosted Docker on a VPS (Hetzner, DigitalOcean, etc.)
- Database: Managed PostgreSQL free tier (Neon, Supabase, or Railway free tier) or self-hosted PostgreSQL
- No Redis, Elasticsearch, or Kubernetes unless a demonstrated requirement justifies it.

## 6. Diagram (textual)

```
[Browser]
    |
[Next.js App]  <-- [PostgreSQL Database]
    |               ^
    |               |
[Auth Sessions]   [ORM: Prisma]
    |
[Public Pages] [Editorial] [Clinical] [Admin]
```

## 7. Assumptions and open questions

- ORM choice: Prisma vs Drizzle — team to decide before implementation (see DECISION_LOG.md)
- Auth provider: NextAuth.js vs Clerk vs self-hosted — to be confirmed
- Hosting provider: to be selected before deployment
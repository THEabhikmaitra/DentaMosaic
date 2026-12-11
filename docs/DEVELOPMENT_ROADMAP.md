# Development Roadmap — DentaMosaic

## Phase 0: Foundation (Day 0 — before coding)

- Repository initialized with documentation, .env.example, linting, TypeScript config
- Stack decisions documented and approved (ORM, auth provider, hosting)
- Database provisioned (PostgreSQL free tier or local Docker)
- Local development environment verified

## Phase 1: Seven-Day MVP (Days 1–7)

| Day | Focus | Deliverables |
|-----|-------|--------------|
| Day 1 | Project scaffold | Next.js + TypeScript + Tailwind + shadcn/ui; Prisma schema; database connected; linting and test tooling configured |
| Day 2 | Public pages | Homepage, about, mission, category listing, article listing with search |
| Day 3 | Article detail + directory | Article detail page with references and revision history; expert directory |
| Day 4 | Auth + roles | Registration, login, role assignment, protected routes, middleware |
| Day 5 | Contributor + submission | Contributor application form; article submission draft workflow |
| Day 6 | Editorial + clinical review | Editorial screening and clinical review workflows; approval-controlled publishing |
| Day 7 | Admin dashboard + hardening | Basic admin dashboard; audit logging; security headers; rate limiting; E2E test smoke suite |

## Phase 2: Post-MVP (to be prioritized)

- Public API (if approved)
- Multi-country localization
- Mobile-responsive refinements
- Advanced search filters
- Newsletter / digest
- Association and university organization profiles

## Success criteria for MVP

- All 14 functional requirements (FR-01 to FR-14) implemented and tested
- Role-based access control enforced on all protected routes
- No secrets in source code
- Zero critical security findings in baseline review
- Application runs locally and builds without errors
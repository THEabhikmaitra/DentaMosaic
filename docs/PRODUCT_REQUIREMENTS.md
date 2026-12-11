# Product Requirements — DentaMosaic

## 1. User roles

1. **Public visitor** — read public articles, categories, expert directory.
2. **Registered member** — all public visitor capabilities, plus contributor application.
3. **Contributor** — registered member with an approved contributor application; can submit articles for review.
4. **Verified dental professional** — identity and credentials verified through a manual process; can author clinical articles and appear in the expert directory.
5. **Clinical reviewer** — verified dental professional with additional reviewer authorization; performs clinical review of articles.
6. **Editorial administrator** — manages editorial screening, publishing status, and contributor applications.
7. **Platform administrator** — full system access, user management, audit logs, system configuration.

Professional verification or reviewer permissions are **never** granted automatically through registration.

## 2. Functional requirements (MVP)

| ID | Requirement |
|----|-------------|
| FR-01 | Public homepage with mission, featured categories, and recent articles |
| FR-02 | About and mission pages |
| FR-03 | Knowledge category listing and browsing |
| FR-04 | Article listing with filters and search (PostgreSQL full-text search) |
| FR-05 | Article detail page with full content, author info, references, revision history |
| FR-06 | Expert directory of verified dental professionals |
| FR-07 | Professional profile pages |
| FR-08 | Contributor application form with admin review |
| FR-09 | Article submission workflow (draft → editorial screening → clinical review → approved → published) |
| FR-10 | Editorial and clinical review workflow with role-based actions |
| FR-11 | Approval-controlled publishing (no auto-publish) |
| FR-12 | References and citations on articles |
| FR-13 | Revision history display |
| FR-14 | Basic administrative dashboard |
| FR-15 | Role-based access control on all admin and editorial routes |
| FR-16 | Audit logging for sensitive administrative actions |

## 3. Non-functional requirements

| Category | Requirement |
|----------|-------------|
| Security | OWASP ASVS reference; server-side authorization; RBAC; secure sessions; CSRF protection; rate limiting; secure HTTP headers; input validation; output encoding; secret scanning; dependency scanning; audit logging |
| Reliability | PostgreSQL primary database; backup and restoration procedures documented |
| Performance | Page load under 3 seconds on 4G; PostgreSQL full-text search for pilot |
| Accessibility | WCAG 2.1 AA target; semantic HTML; keyboard navigation; screen-reader support |
| Maintainability | TypeScript strict mode; ESLint; Vitest unit tests; Playwright E2E tests; documentation alongside implementation |
| Observability | Structured logging; secure error handling (no stack traces to users) |
| Portability | Knowledge data model designed to be portable; no vendor lock-in where avoidable |

## 4. Data domains (pilot)

Users, roles and permissions, professional profiles, credential verification records, organizations, articles, categories, authorship, clinical reviews, editorial reviews, citations/references, article revisions, publication status, contributor applications, audit events.

**No patient health information (PHI)** is collected or stored in the pilot.
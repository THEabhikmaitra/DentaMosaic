# Security Baseline — DentaMosaic

## Reference standard

OWASP Application Security Verification Standard (ASVS) is used as a verification reference. This document does not claim certification or compliance with any standard.

## Non-negotiable controls

| Control | Implementation | Status |
|---------|---------------|--------|
| Server-side authorization | Middleware + route handlers check user role on every protected request | To implement |
| Role-based access control | Role enum on users; permission checks in route handlers and server actions | To implement |
| Secure session management | HttpOnly, Secure, SameSite=Strict cookies; short session timeout; rotation on login | To implement |
| Input validation | Zod schemas on all input boundaries; server-side validation only | To implement |
| Output encoding | Context-aware encoding (HTML, attribute, URL, JS) in templates | To implement |
| CSRF protection | SameSite cookies; CSRF tokens on state-changing operations where applicable | To implement |
| Rate limiting | Middleware-based rate limiting on auth and submission endpoints | To implement |
| Secure HTTP headers | Content-Security-Policy, X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Strict-Transport-Security, Referrer-Policy | To implement |
| Strict environment-variable handling | `.env.example` committed; real `.env` never committed; validation at startup | To implement |
| Secret scanning | Pre-commit hook or CI scan (e.g., trufflehog, gitleaks) | To configure |
| Dependency vulnerability scanning | `npm audit` in CI; Dependabot or equivalent | To configure |
| Audit logging | Immutable audit events table for sensitive administrative actions | To implement |
| Database backup and restoration | Documented procedure; automated backups via hosting provider | To document |
| Secure error handling | Generic error messages to users; stack traces logged server-side only | To implement |
| Protection against unauthorized file access | No public file uploads in MVP; static assets served only | N/A for MVP |
| Separate dev/prod configuration | Distinct env files; production secrets never in source control | To implement |

## Authentication

- Never implement custom cryptographic or authentication code.
- Use a maintained authentication solution (e.g., NextAuth.js/Auth.js) with secure sessions and MFA support.
- Separate professional identity verification from ordinary account authentication.

## Secrets

- Never place secrets in source code or frontend bundles.
- `.env.example` contains only placeholder values.
- Production secrets managed via environment variables or a secrets manager.

## Data privacy

- The pilot does not collect or store patient health information (PHI).
- No HIPAA compliance is claimed.

## To be completed before public release

- Penetration test scope and schedule
- Incident response plan
- Data retention policy
- Backup restoration test
# Threat Model and Risk Register — DentaMosaic

## Methodology

STRIDE-based threat modeling (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege). Risks are scored qualitatively (Low/Medium/High/Critical).

## Threat register

| ID | Threat | STRIDE | Asset | Impact | Likelihood | Risk | Mitigation |
|----|--------|--------|-------|--------|------------|------|------------|
| T-01 | Credential stuffing / brute force on login | Spoofing | User accounts | High | Medium | High | Rate limiting, account lockout, MFA for admins |
| T-02 | Session hijacking via XSS or cookie theft | Spoofing | User sessions | High | Medium | High | HttpOnly, Secure, SameSite=Strict cookies; CSP |
| T-03 | Unauthorized access to admin routes | Elevation of Privilege | Admin dashboard, editorial tools | Critical | Low | High | Server-side RBAC on every route; middleware enforcement |
| T-04 | SQL injection via article submission | Tampering | Database | Critical | Low | High | Parameterized queries via ORM (Prisma); input validation |
| T-05 | XSS in article content rendering | Tampering / Information Disclosure | Article pages | Medium | Medium | Medium | Output encoding; CSP; sanitize rich text |
| T-06 | Unverified user gains clinical reviewer privileges | Elevation of Privilege | Clinical review workflow | Critical | Low | High | Manual verification process; role never auto-granted |
| T-07 | AI-generated clinical content published without human review | Tampering | Published articles | Critical | Low | High | Policy enforcement; human approval gate; audit trail |
| T-08 | Information disclosure via error messages | Information Disclosure | System internals | Low | Medium | Medium | Generic user errors; server-side logging only |
| T-09 | Secrets committed to source control | Information Disclosure | API keys, DB credentials | Critical | Low | High | Secret scanning in CI; `.env.example` only; pre-commit hooks |
| T-10 | Denial of service via article submission spam | Denial of Service | Application availability | Medium | Medium | Medium | Rate limiting; CAPTCHA on public forms; moderation queue |
| T-11 | Tampering with audit logs | Repudiation | Audit events table | High | Low | Medium | Append-only design; restricted DB access; backup integrity |
| T-12 | Supply chain compromise via npm dependency | Tampering | Application code | High | Medium | High | Dependency scanning; lockfile; pinned versions |

## Risk register summary

| Risk level | Count | Primary risks |
|------------|-------|---------------|
| Critical | 4 | T-03, T-04, T-06, T-07 |
| High | 4 | T-01, T-02, T-09, T-12 |
| Medium | 4 | T-05, T-08, T-10, T-11 |
| Low | 0 | — |

## Assumptions

- No patient health information (PHI) is collected or stored.
- Public APIs are out of scope for the pilot.
- Professional identity verification is a manual, out-of-band process.

## Review cadence

Threat model to be reviewed before each release and whenever new functionality is added.
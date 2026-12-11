# Deployment Guide — DentaMosaic

## Target environments

- Development: local machine (Next.js dev server + local PostgreSQL via Docker)
- Staging: preview deployment (same stack as production)
- Production: restricted pilot access; not open to the public until approved

## Recommended hosting (free/open-source tier)

| Component | Option A (managed) | Option B (self-hosted) |
|-----------|-------------------|------------------------|
| Application | Vercel (free tier) | Docker on VPS (Hetzner, DigitalOcean) |
| Database | Neon, Supabase, or Railway (PostgreSQL free tier) | Self-hosted PostgreSQL (Docker) |
| Domain | To be configured before public release | To be configured before public release |

## Environment variables

Configure all variables from `.env.example` in the hosting platform. Never commit real values.

Required at minimum:
- `DATABASE_URL`
- `NEXTAUTH_SECRET` (or equivalent auth secret)
- `NEXT_PUBLIC_APP_URL`

## Deployment steps

1. Provision PostgreSQL database.
2. Run Prisma migrations: `npx prisma migrate deploy`
3. Build application: `npm run build`
4. Start production server: `npm start` (or deploy via platform)
5. Verify health endpoint and smoke tests

## Backup and restoration

- Database backups: automated daily backups via hosting provider; verify restoration quarterly.
- Application code: versioned in Git.
- Environment variables: stored in hosting platform secret store, not in Git.

## Security checklist before production

- [ ] All secrets in environment variables, not source code
- [ ] HTTPS enforced
- [ ] Secure HTTP headers configured
- [ ] Rate limiting active on auth and submission endpoints
- [ ] Database backups tested
- [ ] Audit logging enabled
- [ ] Admin MFA enforced
# Security Policy

## Supported versions

The pre-MVP pilot is not yet in production. Security patches will be applied to the main development branch as issues are identified.

## Reporting a vulnerability

Please report security vulnerabilities privately. Do not open public issues for security concerns.

Contact: security@dentamosaic.example (placeholder — to be configured before public release)

## Security baseline

This project follows OWASP ASVS as a verification reference. See [`docs/SECURITY_BASELINE.md`](./docs/SECURITY_BASELINE.md) for implemented controls.

## What we do not claim

- We do not claim HIPAA compliance.
- We do not claim security certification.
- The pilot does not collect or store patient health information (PHI).

## Secret handling

- Never commit secrets to source control.
- Use `.env.example` as a template; never commit real `.env` files.
- All secrets must be managed through environment variables or a secrets manager in production.

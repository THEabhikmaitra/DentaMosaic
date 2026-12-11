# Role and Permission Matrix — DentaMosaic

## Roles

1. **Public visitor**
2. **Registered member**
3. **Contributor**
4. **Verified dental professional**
5. **Clinical reviewer**
6. **Editorial administrator**
7. **Platform administrator**

## Permission rules

- Professional verification or reviewer permissions are **never** granted automatically through registration.
- Professional identity verification is separate from ordinary account authentication.
- Permissions are cumulative: a higher role inherits permissions from roles below it (unless explicitly restricted).

## Matrix

| Permission | Public | Member | Contributor | Verified Professional | Clinical Reviewer | Editorial Admin | Platform Admin |
|------------|--------|--------|-------------|----------------------|-------------------|-----------------|----------------|
| View public articles | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| View categories and directory | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| View professional profiles | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Register account | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Apply to become contributor | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Submit article draft | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| View own submissions | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Author clinical articles | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Appear in expert directory | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Perform clinical review | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Editorial screening | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Change publication status | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Review contributor applications | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Manage users and roles | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| View audit logs | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| System configuration | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

## Verification requirements

- **Verified dental professional**: manual credential verification required; not auto-granted on registration.
- **Clinical reviewer**: must first be a verified dental professional, then separately authorized for reviewer duties.
- **Editorial administrator**: appointed by platform administrator.
- **Platform administrator**: appointed during initial setup; additional admins require existing platform admin approval.
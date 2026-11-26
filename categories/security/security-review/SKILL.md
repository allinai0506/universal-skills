---
name: security-review
description: Use this skill when adding authentication, handling user input, working with secrets, creating API endpoints, or implementing payment/sensitive features. Provides comprehensive security checklist and patterns.
---

# Security Review Skill

This skill ensures all code follows security best practices and identifies potential vulnerabilities.

## When to Activate

- Implementing authentication or authorization
- Handling user input or file uploads
- Creating new API endpoints
- Working with secrets or credentials
- Implementing payment features
- Storing or transmitting sensitive data
- Integrating third-party APIs

## Security Checklist Overview

Review each applicable area using the detailed patterns and verification steps in `references/`:

| # | Area | Core Rule | Reference |
|---|------|-----------|-----------|
| 1 | **Secrets Management** | Env vars only; never hardcode or commit | [auth-and-input.md](references/auth-and-input.md#1-secrets-management) |
| 2 | **Input Validation** | Schema-validate all inputs; whitelist uploads | [auth-and-input.md](references/auth-and-input.md#2-input-validation) |
| 3 | **SQL Injection** | Parameterized queries / ORM only | [auth-and-input.md](references/auth-and-input.md#3-sql-injection-prevention) |
| 4 | **Auth & Authz** | `httpOnly` cookies, role checks, RLS | [auth-and-input.md](references/auth-and-input.md#4-authentication--authorization) |
| 5 | **XSS Prevention** | Sanitize HTML (DOMPurify), configure CSP | [web-protection-and-data.md](references/web-protection-and-data.md#5-xss-prevention) |
| 6 | **CSRF Protection** | CSRF tokens + `SameSite=Strict` cookies | [web-protection-and-data.md](references/web-protection-and-data.md#6-csrf-protection) |
| 7 | **Rate Limiting** | Limit all APIs; stricter on expensive routes | [web-protection-and-data.md](references/web-protection-and-data.md#7-rate-limiting) |
| 8 | **Sensitive Data** | Redact logs; generic user error messages | [web-protection-and-data.md](references/web-protection-and-data.md#8-sensitive-data-exposure) |
| 9 | **Blockchain (Solana)** | Verify wallet signatures & tx bounds | [blockchain-deps-and-testing.md](references/blockchain-deps-and-testing.md#9-blockchain-security-solana) |
| 10 | **Dependencies** | `npm audit`, committed lockfiles, `npm ci` | [blockchain-deps-and-testing.md](references/blockchain-deps-and-testing.md#10-dependency-security) |

## Verification & Pre-Deployment

- Run automated tests covering 401/403/400/429 responses and complete the 17-item Pre-Deployment Security Checklist in [blockchain-deps-and-testing.md](references/blockchain-deps-and-testing.md#pre-deployment-security-checklist).

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Next.js Security](https://nextjs.org/docs/security)
- [Supabase Security](https://supabase.com/docs/guides/auth)
- [Web Security Academy](https://portswigger.net/web-security)

---

**Remember**: Security is not optional. One vulnerability can compromise the entire platform. When in doubt, err on the side of caution.

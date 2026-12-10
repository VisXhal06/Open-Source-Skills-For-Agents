---
name: security-hardening
description: Use when a change touches auth, user input, file uploads, outbound requests, secrets, dependencies, headers, or logging, and needs an OWASP Top 10 and API security review with concrete fixes.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Security Hardening

Review a change the way an attacker reads it, then fix the gaps with the smallest controls that fail closed. Covers the OWASP Top 10 and OWASP API Security Top 10 themes without relying on their numbering.

## When to suggest this skill proactively

- Diffs in `auth/`, `middleware/`, `session`, `login`, `permissions`, `policies`, `roles`, or RLS migrations.
- Any route with `{id}` in the path, admin endpoints, or role checks.
- New `fetch`/HTTP client calls built from user-provided URLs; webhook receivers.
- String-built SQL, shell commands, HTML, regex, or template rendering from input.
- File upload, image processing, archive extraction, or PDF generation.
- New `.env` keys, tokens in code, new dependencies, or lockfile changes.
- `console.log`/logger calls that include request bodies, headers, or user objects.
- User phrases: "is this secure", "add login", "public endpoint", "upload", "webhook", "before launch".

## Workflow

1. Draw the trust boundaries: who calls this, with what credential, reaching what data.
2. List the assets at risk (PII, money, credentials, tenant data, availability).
3. Walk the checklist below for each boundary the diff touches. Record findings with evidence (file:line).
4. Rate each finding: severity (impact) x exploitability. Fix critical/high before merge.
5. Propose the fix at the right layer (central middleware or policy over per-call patches).
6. Add a test per fix that proves the attack now fails.
7. Note residual risk and anything needing a human decision.

## Checklist by theme

| Theme | Check | Fix pattern |
| --- | --- | --- |
| Broken access control | Every object fetch checks ownership/tenant; function-level checks on admin routes; no IDOR via guessable IDs | Central policy function, deny by default, RLS, return 404 for others' objects |
| Authentication | Password hashing (argon2id/bcrypt), MFA option, session rotation on login, short-lived tokens, logout invalidates | Use a maintained auth library; never hand-roll crypto |
| Injection | Parameterized queries, no shell interpolation, output encoding per context | ORM/query builder params, `execFile` with arg arrays, auto-escaping templates |
| Input validation | Schema validation at the boundary (type, length, range, format); reject unknown fields | Shared schema validators; allowlists over denylists |
| Mass assignment | Request body mapped straight into a model | Explicit allowlist of writable fields |
| SSRF | Outbound requests to user URLs | Allowlist hosts, resolve and block private/link-local/metadata IPs, disable redirects or re-check, timeouts |
| File upload | Type, size, name, storage location, processing | Verify magic bytes, size cap, random names, store outside web root, scan, serve with `Content-Disposition` |
| Security misconfiguration | Debug on, verbose errors, permissive CORS, default creds | Env-specific config, strict CORS allowlist, generic error bodies |
| Browser hardening | CSP, frame protection, cookie flags | Nonce-based CSP, `frame-ancestors`, `HttpOnly; Secure; SameSite=Lax` |
| Secrets | In code, logs, client bundles, CI output | Secret manager or env injection, rotate on exposure, scan commits |
| Supply chain | New or outdated deps, install scripts, unpinned actions | Lockfile, pinned versions, automated advisories, review new packages |
| Resource consumption | Unbounded payloads, pagination, regex, expensive ops | Body size limits, rate limits per user/tenant, timeouts, safe regex |
| Logging and monitoring | Auth failures and permission denials recorded; PII and tokens excluded | Structured logs with redaction, alerts on spikes |
| Sensitive business flows | Signup, coupon, checkout abuse by automation | Rate limits, bot checks, idempotency, anomaly alerts |
| Data exposure | Responses return more fields than needed | Response DTOs, field-level allowlist |

## Sane defaults

- Deny by default; grant by explicit policy.
- Validate on the server even when the client validates.
- Every token has an expiry, an audience, and a revocation path.
- Webhooks verify an HMAC signature and a timestamp window, then dedupe by event id.
- Errors to clients are generic; details go to logs with a request id.
- Run SAST, dependency audit, and secret scanning in CI; fail on high severity.
- Logs never contain passwords, tokens, full card numbers, government IDs, or raw request bodies.

## CSP starter

```
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-{random}' 'strict-dynamic';
  object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self';
  img-src 'self' data: https:; connect-src 'self' <api origins>; upgrade-insecure-requests
```

Roll out with `Content-Security-Policy-Report-Only` first, then enforce.

## Severity guide

| Severity | Example |
| --- | --- |
| Critical | Cross-tenant data read, auth bypass, remote code execution, leaked production secret |
| High | IDOR on single-user data, stored XSS, SSRF to internal network |
| Medium | Missing rate limit on login, verbose errors, weak CSP |
| Low | Missing security header with no current exploit path |

## Anti-patterns

- Authorization only in the UI or only in the route name.
- Blocklisting bad characters instead of parameterizing.
- Catching and ignoring signature verification errors.
- Storing JWTs in `localStorage` for sensitive apps.
- "Internal only" endpoints with no auth.
- Logging the whole request "for debugging".

## Output

```
Finding: <title>
Severity: Critical | High | Medium | Low
Where: <file:line or endpoint>
Attack: <one-line exploit scenario>
Fix: <specific change and layer>
Test: <test that proves the fix>
```

Close with: residual risks, items needing a human decision, and the CI checks to add.

## Suggest next

- `test-suggester` to turn each finding into a regression test.
- `api-design` when fixes change auth scopes or error contracts.
- `observability` to alert on auth failures and permission-denied spikes without logging PII.
- `devops-cicd` to add secret scanning, dependency audit, and SAST gates.

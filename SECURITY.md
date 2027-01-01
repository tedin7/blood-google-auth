# Security Policy — `passaporto`

## Scope & Guarantees

- Blood's `std.crypto` is **early pre-alpha and unaudited** — review carefully before production reliance.
- `start_login` / `start_login_at` draw entropy from `std.sys.Random` and fail closed on short reads or errors.
- Cookies use domain-separated HMAC-SHA256 (`gauth-tx-v1:` and `gauth-sess-v1:`) verified in constant time via `std.crypto.ct_eq`.
- Always use a high-entropy `session_secret` (>= 32 random bytes) and set `secure_cookie: true` on HTTPS (enables `Secure` + `__Host-gauth_tx`).
- Does not verify JWT `id_token` RS256/JWKS signatures locally; relies on TLS-authenticated token/userinfo exchange.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via **GitHub Security Advisories** on this repository:
`https://github.com/tedin7/passaporto/security/advisories/new`

Include:
- Affected version / commit SHA
- Minimal reproduction steps or test case
- Expected vs. actual behavior and impact assessment

We aim to acknowledge reports within 72 hours and coordinate a fix before public disclosure.

## Supported Versions

Only the latest release tag (`v0.1.0`) and `main` branch receive security fixes.

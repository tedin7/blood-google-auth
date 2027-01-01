---
name: passaporto
description: Use when implementing Google OAuth 2.0 Authorization Code + PKCE (S256), domain-separated HMAC-SHA256 signed cookies (`gauth-tx-v1:` / `gauth-sess-v1:`), strict userinfo validation, or open-redirect sanitization in Blood using passaporto (tedin7/passaporto, package `google_auth`).
---

# passaporto

Pure-Blood Google OAuth 2.0 Authorization Code + PKCE (S256), domain-separated HMAC-SHA256 transaction & session cookies, strict JSON parsing, and open-redirect sanitization.

## Install

```sh
blood pkg add github:tedin7/passaporto@v0.1.0 --name google_auth --caps Clock,Random
```

- **Repository:** https://github.com/tedin7/passaporto
- **Live demo & docs:** https://tedin7.github.io/passaporto/
- **Package name:** `google_auth`
- **Capabilities:** caps: [.Clock, .Random] (pure protocol helpers need zero caps; zero .Net/.Fs/.Process, zero unsafe, zero FFI)

## Quick API Map

| You need | You write |
| --- | --- |
| Start OAuth login (CSPRNG + PKCE + tx cookie) | `google_auth.start_login(cfg, "/dashboard")` |
| Verify callback `state` & tx cookie | `google_auth.verify_tx_cookie(cfg, cookie_hdr, state, now)` |
| Exchange code via your HTTPS client | `google_auth.exchange_code_with(cfg, code, tx.code_verifier, post_fn, get_fn)` |
| Mint signed stateless session cookie | `google_auth.encode_session_cookie(cfg, user, 86400)` |
| Verify session cookie in constant time | `google_auth.verify_session_cookie(cfg, cookie_hdr, now)` |
| Reject open redirects | `google_auth.sanitize_return_to(raw_path)` |

## Key Exports

- `src/auth.blood`: `OAuthConfig`, `AuthStart`, `TxPayload`, `SessionUser`, `TokenResponse`, `start_login`, `start_login_at`, `start_login_with_entropy`, `verify_tx_cookie`, `encode_session_cookie`, `verify_session_cookie`, `exchange_code_with`, `pkce_code_challenge_s256`, `sanitize_return_to`, `parse_token_response_json`, `parse_google_userinfo_json`

## Inspect Signatures & Verify

```sh
blood map --sig
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Docs

- `README.md` — full overview, examples, and limits
- `docs/ROADMAP.md` — current features and open expansion areas
- `SECURITY.md` — scope disclaimers and vulnerability reporting
- `llms.txt` — compact machine-readable index

# Roadmap — `blood-google-auth`

> Pure-Blood Google OAuth 2.0 Authorization Code + PKCE (S256), HMAC-SHA256 transaction/session cookies, and strict JSON parsing.

## What It Does Today

- Minimal capabilities (`[.Clock, .Random]`), intentionally decoupled from `pkg/http` and `pkg/tls`.
- Fail-closed CSPRNG reads, domain-separated HMAC-SHA256 cookies (`gauth-tx-v1:`, `gauth-sess-v1:`), and `std.crypto.ct_eq` constant-time signature checks.
- Strict `email_verified == true` check and open-redirect rejection in `sanitize_return_to`.

**Capabilities & safety:** caps: [.Clock, .Random] (pure protocol helpers require zero caps; zero .Net/.Fs/.Process, zero unsafe, zero FFI)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `src/auth.blood` | OAuth config, PKCE `S256`, `start_login*`, HMAC-SHA256 `tx` and `session` cookie signing/verification, `exchange_code_with`, `parse_token_response_json`, `parse_google_userinfo_json`. |
| `src/encoding.blood` | `url_encode`, `url_decode`, `parse_query_param`, `cookie_value`, `base64url_nopad`, `base64url_nopad_decode`, `sanitize_return_to`. |
| `src/auth_tests.blood` | Offline deterministic unit tests covering PKCE, cookies, open-redirect blocking, and strict JSON checks. |

## How We're Expanding It

### Cookie & Redirect Hardening

- Add optional strict mode rejecting duplicate cookie names in `cookie_value` when proxies forward multiple matching cookies.
- Add thorough RFC 7636 PKCE test vector and edge-case tests for `sanitize_return_to`.

### Optional Transport Integration Example

- Document a copy-paste wiring example showing `exchange_code_with` plugged into Blood `0.0.28`'s `pkg/http` + `pkg/tls/awslc`.

### ID Token Structural Inspection

- Document scope clearly and explore optional `id_token` claim inspection (still reminding callers that RS256/JWKS signature verification is not performed locally).

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-google-auth/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-google-auth/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.

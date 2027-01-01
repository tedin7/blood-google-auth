<p align="center">
  <a href="https://tedin7.github.io/passaporto/">
    <img src="site/headline.png" alt="passaporto — Pure-Blood Google OAuth 2.0 Authorization Code + PKCE (S256), domain-separated HMAC-SHA256 transaction & session cookies, strict JSON parsing, and open-redirect sanitization." width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/passaporto/"><strong>Live Site &amp; Interactive Demo</strong></a> &middot;
  <a href="https://github.com/tedin7/passaporto/actions/workflows/ci.yml">CI</a> &middot;
  <a href="docs/ROADMAP.md">Roadmap</a> &middot;
  <a href="CONTRIBUTING.md">Contributing</a> &middot;
  <a href="SECURITY.md">Security</a> &middot;
  <a href="llms.txt">llms.txt</a>
</p>

Pure-Blood Google OAuth 2.0 Authorization Code + PKCE (S256), domain-separated HMAC-SHA256 transaction & session cookies, strict JSON parsing, and open-redirect sanitization.

<p align="center">
  <a href="https://tedin7.github.io/passaporto/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="passaporto live demo preview">
    </picture>
  </a>
</p>

## Install

```sh
blood pkg add github:tedin7/passaporto@v0.1.0 --name google_auth --caps Clock,Random
```

## You Need | You Write

| You need | You write |
| --- | --- |
| Start OAuth login (CSPRNG + PKCE + tx cookie) | `google_auth.start_login(cfg, "/dashboard")` |
| Verify callback `state` & tx cookie | `google_auth.verify_tx_cookie(cfg, cookie_hdr, state, now)` |
| Exchange code via your HTTPS client | `google_auth.exchange_code_with(cfg, code, tx.code_verifier, post_fn, get_fn)` |
| Mint signed stateless session cookie | `google_auth.encode_session_cookie(cfg, user, 86400)` |
| Verify session cookie in constant time | `google_auth.verify_session_cookie(cfg, cookie_hdr, now)` |
| Reject open redirects | `google_auth.sanitize_return_to(raw_path)` |

## Agent Skill

```sh
npx skills add tedin7/passaporto
```

## Help Build It

Pick a scoped task from [open issues](https://github.com/tedin7/passaporto/issues) or paste into your coding agent:

```text
Clone https://github.com/tedin7/passaporto, read AGENTS.md and JOIN.md, pick an open issue, and run blood check --all-errors and BLOOD_NO_VERDICT_CACHE=1 blood test before opening a PR.
```

---

## Security & Scope Note

- Blood's `std.crypto` is **early pre-alpha and unaudited** — review carefully before relying on it in production.
- `start_login` / `start_login_at` draw entropy from `std.sys.Random` and **fail closed** if the CSPRNG fails or returns short buffers.
- Session and transaction cookies use domain-separated HMAC-SHA256 (`gauth-tx-v1:` and `gauth-sess-v1:`) verified in constant time via `std.crypto.ct_eq` over canonical lowercase 64-character hex.
- `sanitize_return_to` rejects anything that does not start with `/` (or starts with `//`, or contains `\`, CR/LF, or ASCII control bytes), preventing open redirects.
- `parse_google_userinfo_json` requires non-empty `sub` and `email` and rejects `email_verified` if present and not boolean `true`.
- Keep `session_secret` high-entropy (at least 32 random bytes). Always set `secure_cookie: true` on HTTPS deployments (enables `Secure` and the `__Host-gauth_tx` cookie prefix).

## Capabilities & Grants

- `caps: [.Clock, .Random]` (only needed for `now_unix_seconds`, `start_login_at`, and `start_login`)
- Zero external dependencies, zero `unsafe`, zero FFI, zero `.Net` / `.Fs` / `.Process`
- The pure protocol helpers (`pkce_code_challenge_s256`, `start_login_with_entropy`, `verify_tx_cookie`, `encode_session_cookie`, `verify_session_cookie`, `clear_session_cookie`, `build_token_exchange_body`, `parse_token_response_json`, `parse_google_userinfo_json`, `exchange_code_with`, `url_encode`, `url_decode`, `parse_query_param`, `cookie_value`, `sanitize_return_to`) require no capabilities at all.

## Install

```sh
blood pkg add github:tedin7/passaporto@v0.1.0 --name google_auth --caps Clock,Random
```

## Public API

```blood
pub const GOOGLE_AUTH_ENDPOINT: str = "https://accounts.google.com/o/oauth2/v2/auth"
pub const GOOGLE_TOKEN_ENDPOINT: str = "https://oauth2.googleapis.com/token"
pub const GOOGLE_USERINFO_ENDPOINT: str = "https://openidconnect.googleapis.com/v1/userinfo"
pub const TX_COOKIE_NAME_SECURE: str = "__Host-gauth_tx"
pub const TX_COOKIE_NAME_INSECURE: str = "gauth_tx"
pub const SESSION_COOKIE_NAME: str = "gauth_sess"
pub const TX_MAX_AGE_SECONDS: i64 = 600

pub struct OAuthConfig {
    pub client_id: str
    pub client_secret: str
    pub redirect_uri: str
    pub session_secret: str
    pub secure_cookie: bool
}

pub struct AuthStart {
    pub auth_url: str
    pub state: str
    pub code_verifier: str
    pub set_cookie_header: str
}

pub struct TxPayload {
    pub code_verifier: str
    pub return_to: str
}

pub struct SessionUser {
    pub sub: str
    pub email: str
    pub name: str
    pub picture: str
    pub exp: i64
}

pub struct TokenResponse {
    pub access_token: str
    pub id_token: Option<str>
}

pub fn is_configured(cfg: OAuthConfig) -> bool
pub fn now_unix_seconds() -> i64 needs { std.sys.Clock }
pub fn tx_cookie_name(cfg: OAuthConfig) -> str
pub fn pkce_code_challenge_s256(code_verifier: str) -> str

pub fn start_login(cfg: OAuthConfig, return_to: str) -> Result<AuthStart, str> needs { std.sys.Random, std.sys.Clock }
pub fn start_login_at(cfg: OAuthConfig, return_to: str, now_unix: i64) -> Result<AuthStart, str> needs { std.sys.Random }
pub fn start_login_with_entropy(cfg: OAuthConfig, return_to: str, state_bytes: [u8], verifier_bytes: [u8], now_unix: i64) -> Result<AuthStart, str>
pub fn verify_tx_cookie(cfg: OAuthConfig, cookie_header: str, query_state: str, now_unix: i64) -> Result<TxPayload, str>

pub fn encode_session_cookie(cfg: OAuthConfig, user: SessionUser, max_age_sec: i64) -> str
pub fn verify_session_cookie(cfg: OAuthConfig, cookie_header: str, now_unix: i64) -> Option<SessionUser>
pub fn clear_session_header(cfg: OAuthConfig) -> str
pub fn clear_tx_header(cfg: OAuthConfig) -> str
pub fn clear_session_cookie(cfg: OAuthConfig) -> str

pub fn build_token_exchange_body(cfg: OAuthConfig, code: str, code_verifier: str) -> str
pub fn parse_token_response_json(json_str: str) -> Result<TokenResponse, str>
pub fn parse_google_userinfo_json(json_str: str) -> Result<SessionUser, str>
pub fn exchange_code_with(
    cfg: OAuthConfig,
    code: str,
    code_verifier: str,
    post_form: (str, str) -> Result<str, str>,
    get_bearer: (str, str) -> Result<str, str>,
) -> Result<SessionUser, str>

pub fn url_encode(s: str) -> str
pub fn url_decode(s: str) -> Result<str, str>
pub fn parse_query_param(query: str, key: str) -> Option<str>
pub fn cookie_value(header: str, name: str) -> Option<str>
pub fn base64url_nopad(bytes: [u8]) -> str
pub fn base64url_nopad_decode(s: str) -> Result<Vec<u8>, str>
pub fn sanitize_return_to(return_to: str) -> str
```

## Transport Design (Why HTTP Is Decoupled)

This root package intentionally avoids depending on `pkg/http` / `pkg/tls` so consumers keep minimal capabilities (`[.Clock, .Random]`) and avoid forced `.Net`/`.Fs`/`.Process` grants. Wire your server's HTTP client (`http.ClientFetch` over TLS 1.3 or any HTTPS transport) into `exchange_code_with`:

```blood
let user = google_auth.exchange_code_with(
    cfg,
    code,
    tx.code_verifier,
    |url, form_body| {
        // POST application/x-www-form-urlencoded to url, return response body JSON
    },
    |url, access_token| {
        // GET url with `Authorization: Bearer <access_token>`, return response body JSON
    },
)
```

In Blood 0.0.19, `pkg/http` + `pkg/tls` is pre-alpha, unaudited, TLS 1.3-only, and IPv4-only. Google's `oauth2.googleapis.com` and `openidconnect.googleapis.com` both serve TLS 1.3 (`TLS_AES_256_GCM_SHA384`, `ecdsa_secp256r1_sha256`) over IPv4, so `http.ClientFetch` can be plugged directly into `exchange_code_with` in servers that already depend on `pkg/http`.

## Limitations

- Implements the OAuth 2.0 Authorization Code + PKCE (`S256`) flow and Google OIDC userinfo endpoint (`openid email profile`).
- Does **not** verify JWT `id_token` RS256/JWKS signatures locally (it relies on the direct TLS-authenticated Google token and userinfo exchanges per OIDC Core).
- Stateless HMAC session cookies cannot be individually revoked before `exp` without an external server-side revocation store or rotating `session_secret`.
- `cookie_value` returns the first matching cookie pair; callers behind proxies that emit duplicate cookies should reject unexpected duplicates at the HTTP layer if needed.

## Development

```sh
blood check --all-errors
blood test --dev
blood lint
blood test --release
```

## License

MIT — see [LICENSE](LICENSE). Built with AI assistance.

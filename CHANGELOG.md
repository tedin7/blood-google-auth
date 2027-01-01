# Changelog — `passaporto`

All notable changes to this project will be documented in this file.

## [Unreleased]
- Added GitHub Pages showcase with live WebCrypto PKCE S256 & HMAC domain-separation verifier (`index.html`, `site/*`).
- Added agent skill (`skills/passaporto/SKILL.md`), `AGENTS.md`, `SECURITY.md`, and `CHANGELOG.md`.

## [0.1.0]
- Initial pure-Blood Google OAuth 2.0 Authorization Code + PKCE (`S256`) package (`google_auth`).
- Domain-separated HMAC-SHA256 cookies, fail-closed CSPRNG, `email_verified == true` check, and `sanitize_return_to`.

# OAuth 2.0 & OpenID Connect Overview

`xauthd` acts as an **OpenID Connect (OIDC) / OAuth 2.0** authorization server using the Authorization Code Grant with **PKCE (`S256`)**, RS256-signed `id_token`s, refresh token rotation, and optional [Dynamic Scope Resolution](../scopes/index.md).

## Authorization Code + PKCE Flow

```mermaid
sequenceDiagram
    participant U as Player (Browser)
    participant App as Web App / Bot
    participant D as xauthd (:8080)

    App->>U: Redirect to /authorize (client_id, redirect_uri, state, code_challenge, nonce, scope)
    U->>D: GET /authorize (renders login.html)
    U->>D: POST /login (username, password)
    D-->>U: JSON { redirect_url: "/consent?..." }
    U->>D: GET /consent (renders consent.html)
    U->>D: POST /consent (action=approve)
    D-->>U: Redirect to redirect_uri?code=...&state=...
    App->>D: POST /token (grant_type=authorization_code, code, code_verifier, client_id, client_secret)
    D-->>App: { access_token, refresh_token, id_token, expires_in }
    App->>D: GET /user (Authorization: Bearer access_token)
    D-->>App: { sub, preferred_username, name, ...custom scopes }
```

## Security & Token Lifecycle Checklist

- **Always store `state`, `codeVerifier`, and `nonce` per login attempt** in the user's session — never share them across concurrent requests.
- **Refresh token rotation:** Calling `POST /token` with `grant_type=refresh_token` **invalidates** the old refresh token and returns a new one. Persist the rotated token immediately.
- **Handle `error=access_denied`:** If the player clicks Deny on `consent.html`, `xauthd` redirects to `redirect_uri?error=access_denied&state=...`.
- **Use HTTPS in production:** Set `[web].issuer_url` to your public `https://` URL behind Nginx / Caddy / Traefik, and never enable `allowInsecureRequests` in production.

## Choose an Integration

| Integration | Language / Platform | Status |
| --- | --- | --- |
| [`js-xauthconnect`](js-sdk.md) | Node.js `>= 20` (TypeScript, ESM, `openid-client` v6) | Active |
| [`oauth2-xauthconnect`](php-league.md) | PHP (`league/oauth2-client`, `guzzlehttp/guzzle >= 8.2`) | Active |
| [`xauthconnect-php-demo-client`](php-demo.md) | PHP + Semantic UI demo app | Reference |
| [`discord-xauth-integration`](discord-bot.md) | Node.js `>= 18` + PostgreSQL (Discord Linked Roles) | Active |
| [`namelessmc-xauthconnect-module`](namelessmc.md) | NamelessMC `>= 2.2.3` forum integration | Active (stale README) |
| Custom Client | Any language supporting OIDC discovery | Use [HTTP API Reference](http-api.md) |

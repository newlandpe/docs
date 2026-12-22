# OAuth 2.0 / OIDC HTTP API Reference

All endpoints are served by `xauthd`'s Axum HTTP server (`[network].web_address`, default `0.0.0.0:8080`). Public URLs advertised in discovery come from `[web].issuer_url`.

## `GET /.well-known/openid-configuration`

Returns the OIDC discovery document:

```json
{
  "issuer": "http://localhost:8080",
  "authorization_endpoint": "http://localhost:8080/authorize",
  "token_endpoint": "http://localhost:8080/token",
  "userinfo_endpoint": "http://localhost:8080/user",
  "introspection_endpoint": "http://localhost:8080/introspect",
  "revocation_endpoint": "http://localhost:8080/revoke",
  "jwks_uri": "http://localhost:8080/jwks",
  "scopes_supported": ["openid", "profile"],
  "response_types_supported": ["code"],
  "grant_types_supported": ["authorization_code", "refresh_token"],
  "id_token_signing_alg_values_supported": ["RS256"]
}
```

## `GET /jwks`

Returns the RSA public keys (`RS256`) used to verify `id_token` signatures:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "alg": "RS256",
      "use": "sig",
      "kid": "default",
      "n": "...",
      "e": "..."
    }
  ]
}
```

## `GET /authorize`

Renders `templates/login.html`.

| Query Param | Required | Description |
| --- | --- | --- |
| `client_id` | Yes | Registered client ID |
| `redirect_uri` | Yes | Callback URL registered for the client |
| `code_challenge` | Yes | PKCE code challenge |
| `code_challenge_method` | Yes | `S256` (recommended) or `plain` |
| `state` | No | Opaque CSRF parameter |
| `nonce` | No | OIDC replay-protection nonce |
| `error` | No | Optional error message displayed in `login.html` |

## `POST /login`

Accepts form-encoded credentials (`username`, `password`) plus passthrough OAuth params (`client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method`, `nonce`).

- **Success:** `{ "redirect_url": "/consent?client_id=...&redirect_uri=...&state=...", "error": null }`
- **Failure:** `{ "redirect_url": null, "error": "Invalid username or password" }`

## `GET /consent` & `POST /consent`

`GET /consent` renders `templates/consent.html` using the authenticated session cookie and passthrough query params.

`POST /consent` requires `action` (`approve` or `deny`) plus the passthrough fields:

- **Approve:** Redirects to `redirect_uri?code=<jwt>&state=...`
- **Deny:** Redirects to `redirect_uri?error=access_denied&state=...`

## `POST /token`

Server-to-server form-encoded (`application/x-www-form-urlencoded`) token exchange.

### `grant_type=authorization_code`

Required form params: `grant_type`, `code`, `redirect_uri`, `client_id`, `client_secret`, and `code_verifier` (when `code_challenge` was sent).

### `grant_type=refresh_token`

Required form params: `grant_type`, `refresh_token`, `client_id`, `client_secret`.

Rotates the refresh token — the previous refresh token is invalidated immediately.

### Success Response

```json
{
  "access_token": "...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "...",
  "id_token": "..."
}
```

### Error Codes

| HTTP Status | Error | Cause |
| --- | --- | --- |
| `400` | `invalid_request` | Missing required parameter (e.g., `refresh_token`) |
| `400` | `invalid_grant` | Invalid/expired/revoked code or refresh token, wrong client, or failed PKCE check |
| `401` | `invalid_client` | Invalid `client_id` or `client_secret` |

## `GET /user`

Requires header `Authorization: Bearer <access_token>`.

If the token includes custom scopes beyond `openid`/`profile`, `xauthd` broadcasts `FETCH_SCOPES` to connected game servers and merges the first non-empty `SCOPE_DATA_RESPONSE` (3-second timeout).

```json
{
  "sub": "player1",
  "preferred_username": "player1",
  "name": "player1",
  "economy:balance": 1500.5,
  "guilds:name": "Warriors"
}
```

Returns `401 invalid_token` when missing, expired, or revoked.

## `POST /introspect`

Form params: `token`, `client_id`, `client_secret`. Returns `401 invalid_client` on bad client credentials.

```json
{
  "active": true,
  "sub": "player1",
  "username": "player1",
  "exp": 1678886400,
  "iat": 1678882800,
  "scope": "openid profile",
  "client_id": "my_client"
}
```

Inactive/unknown tokens return `{ "active": false }`.

## `POST /revoke`

Form params: `token`, `client_id`, `client_secret`. Returns empty `200 OK` on success or `401 invalid_client` on bad client credentials.

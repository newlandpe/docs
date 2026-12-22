# Web Server & MiniJinja Templates

`xauthd` includes a built-in Axum HTTP server (`network.web_address`, default `0.0.0.0:8080`) for OAuth 2.0 / OIDC login, consent, discovery, JWKS, and token endpoints.

## Configuration

```toml
[network]
web_address = "0.0.0.0:8080"

[web]
templates_dir = "./templates"
public_dir = "./public"
issuer_url = "https://auth.example.com"
```

!!! danger "Required directory"
    `xauthd` **panics on startup** if `templates_dir` does not exist. Always create it and populate both required templates before starting the daemon.

Templates are parsed with [MiniJinja](https://docs.rs/minijinja) (Jinja2 syntax) and reloaded from disk on every request — **no restart required** when editing HTML.

## Required Templates

| File | Route | Purpose |
| --- | --- | --- |
| `templates/login.html` | `GET /authorize` | Sign-in form submitting to `POST /login` |
| `templates/consent.html` | `GET /consent` | Scope approval page submitting to `POST /consent` |

### `login.html` Context Variables

| Variable | Type | Description |
| --- | --- | --- |
| `{{ client_id }}` | string | Requesting application's ID |
| `{{ client_name }}` | string | Requesting application's display name |
| `{{ redirect_uri }}` | string | Callback URL after auth |
| `{{ scope }}` | string | Space-separated list of requested scopes |
| `{{ state }}` | string | CSRF / state parameter |
| `{{ code_challenge }}` | string | PKCE code challenge |
| `{{ code_challenge_method }}` | string | `S256` or `plain` |
| `{{ nonce }}` | string | OIDC nonce |
| `{{ error }}` | string \| none | Error message from a failed login attempt |

### `consent.html` Context Variables

| Variable | Type | Description |
| --- | --- | --- |
| `{{ client_id }}` | string | Requesting application's ID |
| `{{ client_name }}` | string | Requesting application's display name |
| `{{ redirect_uri }}` | string | Callback URL after consent |
| `{{ state }}` | string | CSRF / state parameter |
| `{{ username }}` | string | Authenticated player's username |
| `{{ scope }}` | string | Space-separated scopes (pass back in hidden input) |
| `{{ scopes_list }}` | string | Comma-separated scopes for display |
| `{{ code_challenge }}` | string | PKCE code challenge |
| `{{ code_challenge_method }}` | string | `S256` or `plain` |
| `{{ nonce }}` | string | OIDC nonce |

## Static Assets

Any files inside `[web].public_dir` are served under `/static/`:

```text
public/
├── styles.css
└── logo.png
```

```html
<link rel="stylesheet" href="/static/styles.css">
<img src="/static/logo.png" alt="Logo">
```

If `public_dir` is unset or does not exist, static file serving is silently disabled.

## Reverse Proxy Note

In production, bind `web_address = "127.0.0.1:8080"`, set `issuer_url = "https://auth.example.com"`, and terminate TLS in Nginx, Caddy, or Traefik so session cookies, passwords, and OAuth codes always travel over HTTPS.

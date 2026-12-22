# `xauthd.toml` Configuration Reference

Complete reference for every section and key in `xauthd.example.toml`. Validate edits with `./xauth-core config-check` before restarting.

## `[database]`

Uses SeaORM with SQLite, MySQL, or PostgreSQL.

| Key | Default | Description |
| --- | --- | --- |
| `url` | `"sqlite://data.sqlite?mode=rwc"` | Database connection string (`sqlite://`, `mysql://`, or `postgres://`). |

Examples:

```toml
[database]
url = "sqlite://data.sqlite?mode=rwc"
# url = "mysql://user:password@localhost/xauth"
# url = "postgres://user:password@localhost/xauth"
```

!!! tip "Avoid SQLite contention"
    Use MySQL or PostgreSQL for multi-server networks, high join spikes, or [Cluster Mode](clustering.md).

## `[redis]`

Enables horizontal clustering via Redis Pub/Sub `MessageBus`. See [Cluster Mode](clustering.md).

| Key | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | `false` for standalone in-memory mode; `true` for multi-instance Redis Pub/Sub sync. |
| `url` | `"redis://127.0.0.1:6379/"` | Redis connection URI (supports `redis://user:password@host:port/`). |

## `[network]`

| Key | Default | Description |
| --- | --- | --- |
| `rpc_address` | `"127.0.0.1:50052"` | Listen address for the NDJSON-RPC TCP daemon used by game servers. |
| `rpc_secret` | `""` | Optional shared secret required from NDJSON-RPC clients (`SERVER_START` / `Authenticate`). Must match `xauthd.rpc_secret` in game plugins. |
| `web_address` | `"0.0.0.0:8080"` | Listen address for the Axum HTTP server (OAuth 2.0, OIDC, web login/consent). |

!!! warning "Security"
    Only leave `rpc_secret` empty when `rpc_address` is bound to loopback (`127.0.0.1`). For cross-host traffic, set a strong `rpc_secret`, firewall port `50052`, and wrap RPC connections in a private VPN (WireGuard) or TLS proxy.

## `[web]`

| Key | Default | Description |
| --- | --- | --- |
| `templates_dir` | `"./templates"` | Directory containing MiniJinja HTML templates (`login.html`, `consent.html`). **Daemon panics if missing.** |
| `public_dir` | `"./public"` | Static assets directory served under `/static/`. Silently disabled if omitted or missing. |
| `issuer_url` | `"http://localhost:8080"` | Public base URL advertised by `/.well-known/openid-configuration` and `id_token` `iss` claim. |

## `[password_hashing]`

| Key | Default | Description |
| --- | --- | --- |
| `algorithm` | `"BCRYPT"` | Password hashing algorithm: `"BCRYPT"` or `"ARGON2ID"`. |

### `[password_hashing.options.BCRYPT]`

| Key | Default | Description |
| --- | --- | --- |
| `cost` | `10` | Bcrypt work factor (`4`–`31`). Recommended: `10`–`12`. |

### `[password_hashing.options.ARGON2ID]`

| Key | Default | Description |
| --- | --- | --- |
| `memory_cost` | `65536` | Memory limit in KiB (`65536` = 64 MiB). |
| `time_cost` | `4` | Iteration count. |
| `threads` | `1` | Degree of parallelism. |

## `[jwt]`

| Key | Default | Description |
| --- | --- | --- |
| `secret` | `"super_secret_key_..."` | Symmetric secret for internal JWT tokens (such as session and flow tokens). **Always replace in production.** |
| `rsa_private_key_path` | `"private_key.pem"` | PKCS#8 RSA private key for OIDC/JWKS (`RS256`). Auto-generated if absent. |
| `session_ttl` | `86400` | In-game auto-login session lifetime in seconds (24 hours). |
| `auth_code_ttl` | `600` | OAuth 2.0 authorization code lifetime in seconds (10 minutes). |
| `access_token_ttl` | `3600` | OAuth 2.0 access token lifetime in seconds (1 hour). |
| `refresh_token_ttl` | `604800` | OAuth 2.0 refresh token lifetime in seconds (7 days). |

## `[security]`

| Key | Default | Description |
| --- | --- | --- |
| `max_failed_attempts` | `5` | Failed password attempts across game & web before locking the account. |
| `failed_attempts_reset_interval` | `900` | Seconds before the failed-attempt counter resets automatically (15 minutes). |
| `session_ip_check` | `"strict"` | IP check for `ValidateSession`: `"strict"` (exact IP), `"subnet"` (`/24` IPv4 or `/64` IPv6), or `"off"`. |

## `[totp]`

| Key | Default | Description |
| --- | --- | --- |
| `required` | `false` | If `true`, enforces the `totp` step in `login_chain` (players without 2FA must enroll). |

## `[auth_flow]`

| Key | Default | Description |
| --- | --- | --- |
| `register_chain` | `["captcha", "register"]` | Ordered step list for unregistered players. |
| `login_chain` | `["password", "totp"]` | Ordered step list for registered players. |
| `max_attempts_per_step` | `3` | Failed attempts allowed per step before kicking the player. |

See [Auth Flows](auth-flows.md) for native vs delegated plugin steps.

## `[rate_limit]`

| Key | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables rate limiting on login, register, and RPC authentication endpoints. |
| `max_attempts_per_ip` | `10` | Max auth attempts per IP per window. |
| `max_attempts_per_username` | `5` | Max auth attempts per username per window. |
| `window_seconds` | `60` | Sliding window duration in seconds (1 minute). |

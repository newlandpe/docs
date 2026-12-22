# Migrating from Legacy XAuth v1 & XAuthConnect

`xauth-pmmp` v2.0 is **not backward-compatible** with v1.x local databases or the archived `XAuthConnect` plugin.

## What Changed

| Area | Legacy v1 (`Luthfi\XAuth` / `XAuthConnect`) | XAuth v2 (`xauthd`) |
| --- | --- | --- |
| Account storage | Local SQLite/MySQL inside PMMP plugin | Centralized database managed by `xauthd` (SQLite / MySQL / PostgreSQL) |
| PHP extensions | Older gRPC experiments required `ext-grpc` / `ext-protobuf` | Pure PHP TCP/TLS NDJSON-RPC — no extra PHP extensions |
| Auth flow / 2FA | Plugin-local configuration | Centralized `[auth_flow]` (`register_chain`, `login_chain`) in `xauthd.toml` |
| OAuth 2.0 / OIDC | Separate `XAuthConnect` PMMP plugin (archived) | Built into `xauthd` HTTP server (`:8080`) |
| Custom scopes | In-process inside `XAuthConnect` | `FetchScopesEvent` + `ScopePlugin` broadcast over `FETCH_SCOPES` |
| PHP namespace | `Luthfi\XAuth\*` | `Newlandpe\XAuth\*` |

## Plugin Compatibility Impact

Check every XAuth add-on before upgrading a live server:

| Add-on | Works with `xauth-pmmp` v2.0? | Notes |
| --- | --- | --- |
| `BindingManager` | Yes | Registers `binding_manager_2fa` step; set `login_chain = ["password", "binding_manager_2fa"]` in `xauthd.toml` |
| `LoginNotify` | Yes | Listens to `xauth-pmmp` v2 events via `BindingManager` |
| `ServerSelector` | Yes | Checks auth state / delays selector item until `PlayerAuthenticateEvent` |
| All 7 `xauth-scope-*` bridges | Yes | Built for v2 `ScopePlugin` + `FetchScopesEvent` |
| `CaptchaLogin` | Yes | Registers `captcha_login` step via `XAuthAPI`; add to `xauthd.toml` `[auth_flow]` |
| `XAuthConnect` | **No (Archived)** | Replaced by `xauthd` HTTP server |

## Upgrade Checklist

1. **Back up** existing v1 databases, `plugin_data/XAuth/config.yml`, and any custom language files.
2. **Deploy `xauthd`** with a dedicated database (`migrate` runs schema setup).
3. **Configure `xauthd.toml`:**
   - Set `[network].rpc_secret` and strong `[jwt].secret`.
   - Set `[web].issuer_url` to your public HTTPS URL (or localhost for testing).
   - Start with `register_chain = ["register"]` and `login_chain = ["password"]`, then re-enable `totp` / `binding_manager_2fa`.
4. **Update OAuth2 clients:**
   - Point clients to `xauthd`'s `/.well-known/openid-configuration` (default port `8080`, not legacy `8010`).
   - Re-register clients using `./xauth-core admin create-oauth-client`.
   - In NamelessMC, switch Composer package from `xauth/oauth2-xauthconnect` to `newlandpe/oauth2-xauthconnect`.
5. **Replace plugin config:**
   - Back up old `config.yml`, install `xauth-pmmp` v2.0, let it generate `config-version: 2.0`, and copy back your `restrictions`, `protection`, `geoip`, and `waterdog-fix` preferences.
   - Note that `auto_login_enabled` validates tokens via `xauthd`, and old v1 session files are ignored.
6. **Verify in staging** before switching production players.

!!! note "Automatic account-deletion unbinding"
    `BindingManager` no longer automatically unbinds Telegram accounts when an XAuth account is deleted, because accounts are managed centrally in `xauthd`. Use `/tg forceunbind <player>` or `/resetbinding <nickname>` if needed.

# `xauth-pmmp` (PocketMine-MP & Axolotl-PM 5)

!!! warning "Experimental Software (v2.0)"
    `xauth-pmmp` v2.0 is a thin client rewrite for `xauthd`. It is **not** backward-compatible with v1.x local SQLite/MySQL storage.

`xauth-pmmp` connects PocketMine-MP / Axolotl-PM 5 servers to [`xauthd`](../daemon/installation.md) over a single multiplexed non-blocking TCP/TLS **NDJSON-RPC** socket (`DaemonRpcThread`).

- **No extra PHP extensions required:** Works on stock PocketMine-MP / Axolotl-PM binaries without `ext-grpc` or `ext-protobuf`.
- **Single-socket multiplexing:** Shares one connection for RPC calls, pushed daemon commands (`KICK_PLAYER`, `SEND_MESSAGE`, `REQUIRE_REAUTH`), and dynamic OAuth2 `FETCH_SCOPES`.

## Prerequisites

1. A running [`xauthd`](../daemon/installation.md) instance.
2. PocketMine-MP 5 or Axolotl-PM 5.
3. If building from source, virions: `sof3/await-generator`, `jojoe77777/FormAPI`, `newlandpe/libLanguage`.

## Installation

1. Drop `XAuth.phar` into `plugins/`.
2. Start and stop the server once to generate `plugin_data/XAuth/config.yml`.
3. Configure the `xauthd` section (matching `xauthd.toml`):

```yaml
xauthd:
  rpc_address: "127.0.0.1:50052"
  server_id: "pmmp-1"
  rpc_secret: "your-shared-secret"
  tls_ca_cert: ""
  request_timeout_seconds: 5
  reconnect_interval_seconds: 5
  auto_login_enabled: true
  auto_complete_unhandled_steps: false
```

4. Give every server in your network a unique `server_id` and firewall port `50052`.
5. Restart the server. Changes under `xauthd.*` require a full restart (not `/xauth reload`).

See [Client Configuration Reference](config-reference.md) for every remaining key in `config.yml`.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/register <password> <confirm>` | Complete the `register` step in `xauthd` | `xauth.command.register` | `true` |
| `/login <password>` | Complete the `password` step in `xauthd` | `xauth.command.login` | `true` |
| `/totp <code>` | Complete the `totp` 2FA step in `xauthd` | `xauth.command.totp` | `true` |
| `/logout` | End the session on `xauthd` and re-enter auth flow | `xauth.command.logout` | `true` |
| `/xauth help` | Show admin subcommands | `xauth.command.admin` | `op` |
| `/xauth lookup <player>` | Query player status from `xauthd` (`GetPlayerInfo`) | `xauth.command.admin` | `op` |
| `/xauth forcepasswordchange <player>` | Trigger `ForcePasswordChange` in `xauthd` | `xauth.command.admin` | `op` |
| `/xauth status <list\|end> [player]` | Inspect or end an online player's session | `xauth.command.admin` | `op` |
| `/xauth reload` | Reload `config.yml` and refresh visibility | `xauth.command.admin` | `op` |

Password resets and unbans run centrally on the `xauthd` host via `xauth-core admin reset-password` / `xauth-core admin unban`.

## Local Auto-Login Cache

When `xauthd.auto_login_enabled: true`, session JWTs are stored in `plugin_data/XAuth/sessions.json` (debounced async writes, automatic pruning of expired tokens). On join, the plugin validates the cached JWT with `xauthd`'s `ValidateSession(session_token, ip_address)` according to `[security].session_ip_check` in `xauthd.toml`.

## Localization

Default messages ship in `en_US`, `uk_UA`, and `id_ID` via `libLanguage`. The `language` key controls fallback messages when no player locale is available (console, kick reasons, scheduled tasks).

## ScoreHud Tags

Values for `is_authenticated`, `is_registered`, and `is_locked` can be customized in `plugin_data/XAuth/languages/<locale>.yml` (default: `Yes` / `No`).

| Tag | Description |
| --- | --- |
| `{xauth.is_authenticated}` | Whether the player is authenticated |
| `{xauth.is_registered}` | Whether the player is registered in `xauthd` |
| `{xauth.is_locked}` | Whether the account is banned/locked in `xauthd` |
| `{xauth.authenticated_players}` | Online authenticated player count |
| `{xauth.unauthenticated_players}` | Online unauthenticated player count |

```yaml
scoreboard:
  title: "§l§bMy Server"
  lines:
    - "§eAuthenticated: §a{xauth.is_authenticated}"
    - "§eRegistered: §a{xauth.is_registered}"
    - "§eAuth Players: §b{xauth.authenticated_players}"
    - "§eUnauth Players: §b{xauth.unauthenticated_players}"
```

## PlaceholderAPI Placeholders

| Placeholder | Description |
| --- | --- |
| `%xauth_is_authenticated%` | Whether the player is authenticated |
| `%xauth_is_registered%` | Whether the player is registered |
| `%xauth_is_locked%` | Whether the account is locked |
| `%xauth_authenticated_players%` | Online authenticated player count |
| `%xauth_unauthenticated_players%` | Online unauthenticated player count |

## Developer Integration

- [PHP API & Events (`XAuthAPI`, `Domain\Event`)](../developers/pmmp-api.md)
- [Custom Authentication Steps](../developers/custom-steps.md)
- [Custom Dynamic Scopes (`ScopePlugin`)](../developers/custom-scopes.md)

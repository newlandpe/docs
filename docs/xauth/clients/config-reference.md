# Client Configuration Reference (`config.yml`)

Complete key-by-key reference for `config.yml` in both **`xauth-pmmp`** (`plugin_data/XAuth/config.yml`) and **`xauth-java`** (`plugins/XAuth/config.yml`). Both use `config-version: 2.0`.

## `xauthd` Connection

Changes under `xauthd.*` require a **server restart** — `/xauth reload` does not rebuild the NDJSON-RPC socket.

| Key | Default | Description |
| --- | --- | --- |
| `xauthd.rpc_address` | `"127.0.0.1:50052"` | `host:port` of the `xauthd` NDJSON-RPC listener. |
| `xauthd.server_id` | `"pmmp-1"` / `"java-1"` | Unique identifier for this game server instance in `xauthd`. |
| `xauthd.rpc_secret` | `""` | Shared secret matching `[network].rpc_secret` in `xauthd.toml`. |
| `xauthd.tls_ca_cert` | `""` | Optional PEM CA certificate path for TLS RPC connections. |
| `xauthd.request_timeout_seconds` | `5` | Timeout for individual RPC requests. |
| `xauthd.reconnect_interval_seconds` | `5` | Delay before reconnecting after a dropped daemon socket. |
| `xauthd.auto_login_enabled` | `true` | Validate cached JWTs from `sessions.json` via `ValidateSession`. |
| `xauthd.auto_complete_unhandled_steps` | `false` | If `false`, kick players when a custom step has no registered handler. |

## General, UI & Session

| Key | Default | Description |
| --- | --- | --- |
| `language` | `en_US` | Fallback locale when a player's locale is unavailable (`en_US`, `uk_UA`, `id_ID`). |
| `enable_titles` | `true` | Show login/registration titles on join. |
| `forms.enabled` | `false` | Use Bedrock forms instead of commands (PMMP, PNX, Cloudburst only). |
| `forms.kick-on-close` | `false` | Kick unauthenticated players who close the auth form. |
| `forms.register.rules_toggle.enabled` | `true` | Include a rules acceptance toggle on the registration form. |
| `command_settings.force_change_immediate` | `true` | Immediately kick players on `/xauth forcepasswordchange`. |
| `command_settings.allow_logout_command` | `true` | Allow players to execute `/logout`. |
| `session.login-timeout` | `30` | Seconds allowed to authenticate before kick (`0` disables). **Must be `>=` `BindingManager` `2fa-timeout-seconds` when using Telegram 2FA.** |
| `ip_limits.max_joins_per_ip` | `0` | Max concurrent connections per IP (`0` disables). |

## `restrictions` (Unauthenticated Players)

| Key | Default | Description |
| --- | --- | --- |
| `allow_chat` | `false` | Allow sending chat messages. |
| `allow_movement` | `true` | Allow moving (`false` freezes player in place). |
| `allow_damage_receive` | `false` | Allow taking damage. |
| `allow_damage_deal` | `false` | Allow dealing damage. |
| `allow_block_breaking` | `false` | Allow breaking blocks. |
| `allow_block_placing` | `false` | Allow placing blocks. |
| `allow_item_dropping` | `false` | Allow dropping items. |
| `allow_block_interaction` | `false` | Allow interacting with chests, doors, buttons, etc. |
| `allow_item_use` | `false` | Allow using items. |
| `allow_item_pickup` | `false` | Allow picking up ground items. |
| `allow_inventory_open` | `false` | Allow opening inventories. |
| `allow_inventory_transaction` | `false` | Allow moving items inside an open inventory (requires `allow_inventory_open: true`). |
| `allow_crafting` | `false` | Allow crafting items. |
| `allowed_commands` | `["login", "register", "totp"]` | Lowercase command names (no leading `/`) permitted before login. |

## `protection`

| Key | Default | Description |
| --- | --- | --- |
| `force_survival` | `true` | Force survival mode until authenticated. |
| `teleport.enabled` | `true` | Teleport unauthenticated players to a safe spot. |
| `teleport.return_to_original_position` | `true` | Return player to their previous position after login. |
| `teleport.world` | `"world"` | Safe-spawn world name. |
| `teleport.coords.{x,y,z}` | `128.5, 70.0, 128.5` | Safe-spawn coordinates. |
| `protect_player_state` | `true` | Save, hide, and restore inventory/armor/off-hand (plus effects/health/XP on PMMP and Paper). |
| `apply_blindness` | `true` | Top-level key on `xauth-pmmp`; nested under `protection.apply_blindness` on `xauth-java` (Paper/Spigot only). |

## Visibility

| Platform | Keys |
| --- | --- |
| **`xauth-pmmp`** | `in_world_visibility.mode` (`"packets"` \| `"effect"` \| `"none"`), `in_world_visibility.hide_others_from_unauthenticated` (`true`), `player_list_visibility.hide` (`true`), `player_list_visibility.hide_others_from_unauthenticated` (`false`). |
| **`xauth-java`** | `visibility.hide_unauthenticated` (`true`, in-world + Tab list), `visibility.hide_others_from_unauthenticated` (`true`). |

## `geoip`

| Key | Default | Description |
| --- | --- | --- |
| `geoip.enabled` | `false` | Enable country lookup via `ip-api.com`. |
| `geoip.mode` | `"blacklist"` | `"blacklist"` or `"whitelist"`. |
| `geoip.country-list` | `[]` | ISO country codes (e.g. `RU`, `BY`, `CN`) or `"LOCALHOST"`. |
| `geoip.network.force-resolve-hosts` | `{}` | Optional hostname-to-IP overrides (e.g. `"ip-api.com"`). |
| `geoip.network.custom-ca-bundle` | `""` | Optional custom CA PEM bundle path. |

## `waterdog-fix` (Bedrock Proxy Only)

Applies to `xauth-pmmp`, PowerNukkitX, and Cloudburst Nukkit (ignored on Paper/Spigot):

| Key | Default | Description |
| --- | --- | --- |
| `waterdog-fix.enabled` | `false` | Extract real player IP/XUID from `Waterdog_IP` / `Waterdog_XUID` JWT claims. |
| `waterdog-fix.force-players-to-waterdog` | `false` | Kick connections missing WaterdogPE claims. |
| `waterdog-fix.waterdog-bind-address` | `"127.0.0.1"` | Trusted proxy IP/hostname allowed to forward player claims. |

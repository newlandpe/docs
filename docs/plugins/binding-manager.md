# BindingManager

Bind player Minecraft accounts to Telegram private chats for two-factor authentication (2FA), login notifications, and `/myinfo` lookups.

- **Repository:** [newlandpe/BindingManager](https://github.com/newlandpe/BindingManager)
- **Requirements:** PocketMine-MP API `5.0.0`, optional `XAuth` v2 (`softdepend` — required only for 2FA)

## Setup

1. Create a bot with [@BotFather](https://t.me/BotFather) (`/newbot`) and copy the bot token.
2. Get your numeric Telegram User ID via [@my_id_bot](https://t.me/my_id_bot).
3. Edit `plugin_data/BindingManager/config.yml`.

## Configuration Reference

| Key | Default | Description |
| --- | --- | --- |
| `telegram-token` | `"YOUR_TELEGRAM_BOT_TOKEN"` | Telegram Bot API token. |
| `language` | `"en"` | Plugin & bot language (`en`, `uk`). |
| `code-length-bytes` | `3` | Generated code length in bytes (`3` = 6 hex chars). |
| `binding-code-timeout-seconds` | `300` | Expiration time for binding/unbinding codes (seconds). |
| `2fa-timeout-seconds` | `120` | Expiration time for Telegram 2FA login prompts (seconds). |
| `admins` | `[]` | List of numeric Telegram User IDs with bot admin access. |
| `database.type` | `"sqlite"` | Storage backend: `"sqlite"` or `"mysql"`. |
| `database.sqlite.file` | `"bindings.sqlite"` | SQLite file path inside `plugin_data/BindingManager/`. |
| `database.mysql.*` | — | `host`, `port`, `user`, `password`, `schema`. |
| `database.worker-limit` | `1` | Max concurrent SQL workers (`1` for SQLite; `2+` for MySQL). |
| `network.force-resolve-hosts` | `{}` | Optional hostname → IP map for cURL DNS issues. |
| `network.custom-ca-bundle` | `""` | Optional PEM CA bundle path for cURL SSL issues. |

## Enabling XAuth v2 Telegram 2FA

`BindingManager` registers the custom `binding_manager_2fa` step with `xauth-pmmp`. Add it to `login_chain` in **`xauthd.toml`**:

```toml
[auth_flow]
register_chain = ["register"]
login_chain = ["password", "binding_manager_2fa"]
```

- Players without a Telegram binding or with 2FA disabled automatically skip `binding_manager_2fa`.
- Set `session.login-timeout` in `plugin_data/XAuth/config.yml` to be **`>= 2fa-timeout-seconds`** (otherwise XAuth kicks the player before they finish tapping Approve in Telegram).

!!! warning "Multi-server polling limit"
    Telegram long-polling (`getUpdates`) must run on **only one** server instance per bot token (typically your lobby server). Running polling on multiple servers with the same token causes dropped/conflicting updates.

!!! note "Account deletion unbinding"
    Automatic unbinding on XAuth account deletion is not supported in v2 because `xauthd` owns accounts centrally. Use `/tg forceunbind <player>` or `/resetbinding <nickname>` if needed.

## Commands & Permissions

### In-Game Commands

| Command | Permission | Default | Description |
| --- | --- | --- | --- |
| `/confirm <code>` | `bindingmanager.command.confirm` | `true` | Confirm a binding or unbinding code from the bot. |
| `/tg help` | `bindingmanager.command.tg` | `true` | Show `/tg` help (includes admin commands if permitted). |
| `/tg unbind confirm <code>` | `bindingmanager.command.tg` | `true` | Confirm unbinding initiated in Telegram. |
| `/tg forceunbind <player>` | `bindingmanager.command.forceunbind` | `op` | Forcibly remove a player's Telegram binding. |

### Telegram Bot Commands

- **Players:** `/start`, `/binding <nickname>`, `/myinfo <nickname>`, `/unbind <nickname>`, `/2fa <enable|disable|status> <nickname>`, `/help`
- **Admins:** `/adminplayerinfo <nickname>`, `/resetbinding <nickname>`

## Developer API

### Check Binding Status (Async)

```php
$bm = $this->getServer()->getPluginManager()->getPlugin("BindingManager");
if ($bm instanceof \newlandpe\BindingManager\Main) {
    $bm->getDataProvider()?->isPlayerNameBound($player->getName(), function (bool $isBound): void {
        if ($isBound) {
            // Player is bound
        }
    });
}
```

### Events (`newlandpe\BindingManager\Event`)

| Event | Cancellable | Purpose |
| --- | --- | --- |
| `PlayerDataInfoEvent` | No | Add custom placeholders to `/myinfo` via `$event->addPlaceholder($key, $value)`. **First-come, first-served** if keys collide. |
| `SendNotificationEvent` | — | Dispatch `new SendNotificationEvent($player, $htmlMessage)` to send a Telegram alert (if bound & notifications enabled). |
| `AccountBoundEvent` | Yes | Triggered when binding completes (`getPlayer()`, `getTelegramId()`). |
| `AccountUnboundEvent` | No | Triggered on unbind (`getPlayer(): IPlayer` — may be offline, `getTelegramId()`). |

When customizing `/myinfo` templates, edit files in `plugin_data/BindingManager/languages/` (not inside the plugin JAR/PHAR).

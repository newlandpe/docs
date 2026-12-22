# LoginNotify

Dispatches player login, registration, and failed authentication notifications through [`BindingManager`](binding-manager.md)'s `SendNotificationEvent`.

- **Repository:** [newlandpe/LoginNotify](https://github.com/newlandpe/LoginNotify)
- **Requirements:** PocketMine-MP API `5.0.0`, **`depend: [BindingManager]`**, optional `XAuth` v2 (`softdepend`)

## How It Works

- **With `XAuth` installed:** Registers `XAuthEventListener` and fires alerts after `PlayerAuthenticateEvent` (`manual`, `auto`, `registration`) and `PlayerAuthenticationFailedEvent`.
- **Without `XAuth`:** Falls back to `PlayerLoginEvent` (`MONITOR`, ignoring cancelled logins).
- Automatically HTML-escapes `{player}` and `{ip}` before dispatching to Telegram.

## Configuration

`plugin_data/LoginNotify/config.yml`:

```yaml
notify:
  manual: true          # Manual password logins (or all logins without XAuth)
  auto: false           # Automatic session logins (requires XAuth)
  registration: true    # Completed registrations (requires XAuth)
  failed_attempts: false # Failed auth attempts (requires XAuth)

# Available placeholders: {player}, {ip}, {type}, {attempts}
messages:
  login: "Player <b>{player}</b> logged in from IP: <code>{ip}</code> ({type})"
  registration: "Player <b>{player}</b> registered from IP: <code>{ip}</code>"
  failed_attempt: "Failed login attempt #{attempts} for <b>{player}</b> from IP: <code>{ip}</code>"
```

## Production Tips

- **Keep `auto: false`** unless players specifically want alerts on every proxy transfer / session auto-login.
- **Enable `failed_attempts: true`** on high-value accounts to spot brute-force attempts early.
- **Safe Telegram HTML tags:** Stick to `<b>`, `<i>`, `<u>`, `<s>`, `<code>`, `<pre>`, `<a href="...">`. Unsupported HTML tags cause Telegram API rejections.
- **Multi-server note:** If `LoginNotify` runs on both lobby and survival backends with `auto: true`, players get duplicate alerts during server transfers. Usually you only need `LoginNotify` on your entry/lobby server.

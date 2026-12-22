# Stack Recipe: Secure Bedrock Lobby

Recommended production lobby stack combining centralized authentication, Telegram 2FA, login alerts, and WaterdogPE server selection.

## Components

1. **`xauthd`** (Rust daemon with PostgreSQL or MySQL)
2. **`xauth-pmmp`** v2.0 (PocketMine-MP 5 / Axolotl-PM 5)
3. **`BindingManager`** (Telegram binding + `binding_manager_2fa` step)
4. **`LoginNotify`** (Telegram alerts for logins and failed attempts)
5. **`ServerSelector`** (WaterdogPE compass + form, gated by `PlayerAuthenticateEvent`)

!!! tip "Optional `CaptchaLogin`"
    To require a map captcha before registration/login, install `CaptchaLogin` + `ImageOnMap` and add `"captcha_login"` to `register_chain` or `login_chain` in `xauthd.toml`. Ensure `session.login-timeout` covers `captcha-timeout-seconds`.

## 1. `xauthd.toml`

```toml
[database]
url = "postgres://user:password@127.0.0.1/xauth"

[network]
rpc_address = "127.0.0.1:50052"
rpc_secret = "change-this-random-secret"
web_address = "127.0.0.1:8080"

[auth_flow]
register_chain = ["register"]
login_chain = ["password", "binding_manager_2fa"]
max_attempts_per_step = 3
```

## 2. `plugin_data/XAuth/config.yml`

```yaml
xauthd:
  rpc_address: "127.0.0.1:50052"
  server_id: "lobby-1"
  rpc_secret: "change-this-random-secret"
  auto_login_enabled: true
  auto_complete_unhandled_steps: false

session:
  login-timeout: 120 # Must be >= BindingManager's 2fa-timeout-seconds!

waterdog-fix:
  enabled: true
  force-players-to-waterdog: true
  waterdog-bind-address: "127.0.0.1"
```

## 3. `plugin_data/BindingManager/config.yml`

```yaml
telegram-token: "YOUR_BOT_TOKEN"
2fa-timeout-seconds: 120
admins:
  - 123456789
database:
  type: "mysql" # Or sqlite if only the lobby reads bindings
```

## 4. `plugin_data/LoginNotify/config.yml`

```yaml
notify:
  manual: true
  auto: false
  registration: true
  failed_attempts: true
```

## 5. `plugin_data/ServerSelector/config.yml`

Configure `servers[]` with exact WaterdogPE backend names (e.g., `survival-1`). Because `XAuth` is installed, players receive the selector compass only after `PlayerAuthenticateEvent` completes.

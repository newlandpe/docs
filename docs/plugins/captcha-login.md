# CaptchaLogin

Displays a map-based image captcha in a player's hand during login (powered by `ImageOnMap` and `tarunk04`'s captcha generator).

- **Repository:** [newlandpe/CaptchaLogin](https://github.com/newlandpe/CaptchaLogin)
- **Requirements:** PocketMine-MP API `5.0.0`, `ImageOnMap`, `XAuth` v2 (`xauth-pmmp`), **PHP `gd` extension** (plus FreeType when `use-freetype: true`)

## `xauthd.toml` Setup

`CaptchaLogin` registers the custom `captcha_login` step via `XAuthAPI`. Add it to `register_chain` and/or `login_chain`:

```toml
[auth_flow]
register_chain = ["captcha_login", "register"]
login_chain = ["password", "captcha_login"]
```

Ensure `session.login-timeout` in `plugin_data/XAuth/config.yml` is at least `captcha-timeout-seconds`.

## Prerequisites Check

Verify PHP has `gd` and FreeType before installing:

```bash
php -r "var_dump(extension_loaded('gd'), function_exists('imagettftext'));"
```

If `imagettftext` is `false`, set `use-freetype: false` in `config.yml` or install a PHP build with FreeType support.

## Configuration

`plugin_data/CaptchaLogin/config.yml`:

| Key | Default | Description |
| --- | --- | --- |
| `use-freetype` | `true` | Render TrueType fonts (requires FreeType in PHP `gd`). |
| `captcha-scale` | `1.0` | Image scale factor. |
| `captcha-length` | `5` | Number of characters (`1`–`8`). |
| `character-set` | `"ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"` | Allowed characters. |
| `case-sensitive-captcha` | `true` | Require exact case match. |
| `captcha-timeout-seconds` | `60` | Time limit to solve (`0` disables). |
| `captcha-max-attempts` | `3` | Wrong attempts before `captcha-failure-action`. |
| `captcha-failure-action` | `"kick"` | `"kick"` or `"regenerate_captcha"`. |
| `captcha-display-mode` | `"always"` | `"always"`, `"unregistered_only"`, `"on_failed_login"`, `"on_ip_change"`, `"permission_based"`. |
| `failed-login-attempts-threshold` | `3` | Threshold for `on_failed_login`. |
| `force-captcha-on-failure` | `true` | Cancel `PlayerAuthenticationFailedEvent` (non-fatal only), pause XAuth's kick timer, trigger captcha immediately, and reprompt login after completion. |
| `restart-xauth-kick-timer` | `true` | Restart XAuth's login kick timer after solving a forced manual captcha. |

## Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `captchalogin.bypass` | `op` | Bypass captcha when `captcha-display-mode: permission_based`. |

## Proxy Caveat (`on_ip_change`)

Behind WaterdogPE or another proxy, ensure real client IP forwarding is configured — otherwise every player shares the proxy IP and `on_ip_change` will not distinguish users.

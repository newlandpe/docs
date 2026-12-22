# CaptchaLogin

Displays a map-based image captcha in a player's hand during login (powered by `ImageOnMap` and `tarunk04`'s captcha generator).

- **Repository:** [newlandpe/CaptchaLogin](https://github.com/newlandpe/CaptchaLogin)
- **Requirements:** PocketMine-MP API `5.0.0`, `ImageOnMap`, `XAuth`, **PHP `gd` extension** (plus FreeType when `use-freetype: true`)

!!! danger "Legacy XAuth v1.x API only"
    `CaptchaLogin` currently imports `Luthfi\XAuth\*` (XAuth v1.x) and has **not** yet been ported to `xauth-pmmp` v2.0 (`Newlandpe\XAuth`). It will not hook into `xauth-pmmp` v2 until updated.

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
| `force-captcha-on-failure` | `true` | Pause XAuth kick timer and trigger captcha immediately on threshold. |
| `restart-xauth-kick-timer` | `true` | Restart XAuth kick timer after solving forced captcha. |

## Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `captchalogin.bypass` | `op` | Bypass captcha when `captcha-display-mode: permission_based`. |

## Proxy Caveat (`on_ip_change`)

Behind WaterdogPE or another proxy, ensure real client IP forwarding is configured — otherwise every player shares the proxy IP and `on_ip_change` will not distinguish users.

# Server Plugins

PocketMine-MP plugins developed by NewLand Games, spanning authentication addons, Telegram 2FA/notifications, lobby navigation, localization, observability, and inventory management.

## Plugin Interaction Map

```mermaid
flowchart LR
    XAuth["xauth-pmmp (v2)"] <-->|"binding_manager_2fa step"| BM["BindingManager (Telegram)"]
    XAuth -->|"PlayerAuthenticateEvent / FailedEvent"| LN["LoginNotify"]
    LN -->|"SendNotificationEvent"| BM
    XAuth -->|"PlayerAuthenticateEvent"| SS["ServerSelector (WaterdogPE)"]
    XAuth -.->|"Legacy v1 API only!"| CL["CaptchaLogin (ImageOnMap)"]
```

## Overview

| Plugin | PMMP API | Dependencies | Status |
| --- | --- | --- | --- |
| [`BindingManager`](binding-manager.md) | `5.0.0` | `softdepend: [XAuth]` | Active |
| [`LoginNotify`](login-notify.md) | `5.0.0` | `depend: [BindingManager]`, `softdepend: [XAuth]` | Active |
| [`CaptchaLogin`](captcha-login.md) | `5.0.0` | `depend: [ImageOnMap, XAuth]`, PHP `gd` | Legacy API (`Luthfi\XAuth`) |
| [`LanguageManager`](language-manager.md) | `5.0.0` | Bundled `libLanguage` | Active |
| [`ServerSelector`](server-selector.md) | `5.0.0` | `softdepend: [XAuth]`, WaterdogPE | Active |
| [`PrometheusExporter`](prometheus-exporter.md) | `5.19.0` | None (`load: POSTWORLD`) | Active |
| [`AdvancedInventory`](advanced-inventory.md) | `4.0.0` | None | Legacy API (PMMP 4) |
| [`WebAuth`](web-auth.md) | `5.0.0` | `pmmp-webserver` virion | PoC / Unmaintained |

For ChostPulse monitoring plugins (PMMP 5.30+ and Bukkit/Spigot), see the [ChostPulse tab](../chost-pulse/index.md).

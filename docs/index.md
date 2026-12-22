# NewLand Games Documentation

Unified documentation for **NewLand Games** (`newlandpe`) — open-source authentication services, Minecraft server plugins, libraries, monitoring tools, and CI automation.

## Start by Role

<div class="grid cards" markdown>

-   :material-shield-lock: **Server Owners & Network Admins**

    Deploy centralized authentication with `xauthd`, connect PocketMine-MP or Java servers, and configure anti-bot / 2FA protection.

    [:octicons-arrow-right-24: XAuth Quickstart](xauth/quickstart.md)

-   :material-server-network: **PocketMine-MP Administrators**

    Configure Telegram account binding, login alerts, map captchas, server selectors, localization, and Prometheus metrics.

    [:octicons-arrow-right-24: Compatibility Matrix](compatibility.md)

-   :material-code-braces: **Plugin & Web Developers**

    Build custom auth steps, dynamic OAuth2 scopes, Node.js / PHP OIDC integrations, and PocketMine-MP virions.

    [:octicons-arrow-right-24: NDJSON-RPC Protocol](xauth/developers/rpc-protocol.md)

-   :material-swap-horizontal: **Migrating from Legacy XAuth**

    Move from `xauth-pmmp` v1.x (local SQLite/MySQL) or archived `XAuthConnect` to the `xauthd` v2 architecture.

    [:octicons-arrow-right-24: Migration Guide](xauth/migration.md)

</div>

## Documentation Roadmap

This site is organized into six top-level tabs:

| Section | Coverage | Status |
| --- | --- | --- |
| **Home** | Overview, role-based entry points, compatibility matrix | Live |
| **XAuth Ecosystem** | `xauthd`, `xauth-pmmp`, `xauth-java`, 7 scope bridges, OAuth2/OIDC, SDKs, RPC spec, developer APIs | Live |
| **Server Plugins** | `BindingManager`, `LoginNotify`, `CaptchaLogin`, `LanguageManager`, `ServerSelector`, `PrometheusExporter`, `AdvancedInventory`, `WebAuth` | Live |
| **ChostPulse** | Stateless push-model monitoring, Cloudflare/Vercel/Netlify backend, PMMP & Bukkit plugins, badges | Live |
| **Developers & Virions** | `libLanguage`, `libAsyncHttp`, `php-jwt-virion`, `xauth-captcha`, `pmmp-phar-action`, `newland-rp` | Live |
| **Guides & Ops** | Security hardening, proxy topologies (WaterdogPE), secure lobby stack, troubleshooting | Live |

## Support & Source Code

- Repositories & issue trackers: [github.com/newlandpe](https://github.com/newlandpe)
- Contact: [hello@fyennyi.pp.ua](mailto:hello@fyennyi.pp.ua)

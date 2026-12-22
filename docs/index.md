# NewLand Games Documentation

Welcome to the documentation hub for **NewLand Games** (`newlandpe`) — open-source plugins, libraries, and tools for Minecraft servers.

!!! info "Work in progress"
    Documentation is currently being migrated from the archived `xauth-docs` / `nextjs-xauth-site` repositories into this unified MkDocs site.

## Projects

### XAuth Ecosystem

- [`xauthd`](https://github.com/newlandpe/xauthd) — centralized authentication daemon written in Rust (NDJSON-RPC over TCP/TLS, JWT, OAuth 2.0 / OIDC)
- [`xauth-pmmp`](https://github.com/newlandpe/xauth-pmmp) — PocketMine-MP / Axolotl-PM 5 client plugin for `xauthd`
- [`xauth-java`](https://github.com/newlandpe/xauth-java) — Java client plugins for Nukkit and Paper
- [`xauth-captcha`](https://github.com/newlandpe/xauth-captcha) — CAPTCHA generator library written in Rust
- [`js-xauthconnect`](https://github.com/newlandpe/js-xauthconnect) — TypeScript OAuth 2.0 / OIDC client
- [`oauth2-xauthconnect`](https://github.com/newlandpe/oauth2-xauthconnect) — PHP OAuth 2.0 client provider for `league/oauth2-client`
- [`xauthconnect-php-demo-client`](https://github.com/newlandpe/xauthconnect-php-demo-client) — PHP demo client for Authorization Code Flow with PKCE
- [`discord-xauth-integration`](https://github.com/newlandpe/discord-xauth-integration) — Discord linked roles bot
- [`namelessmc-xauthconnect-module`](https://github.com/newlandpe/namelessmc-xauthconnect-module) — NamelessMC OAuth2 module
- **Scope providers:**
  [`bedrockeconomy`](https://github.com/newlandpe/xauth-scope-bedrockeconomy),
  [`economyapi`](https://github.com/newlandpe/xauth-scope-economyapi),
  [`piggyfactions`](https://github.com/newlandpe/xauth-scope-piggyfactions),
  [`playedtime`](https://github.com/newlandpe/xauth-scope-playedtime),
  [`pureperms`](https://github.com/newlandpe/xauth-scope-pureperms),
  [`ranksystem`](https://github.com/newlandpe/xauth-scope-ranksystem),
  [`simpleeconomy`](https://github.com/newlandpe/xauth-scope-simpleeconomy)

### PocketMine-MP Plugins

- [`BindingManager`](https://github.com/newlandpe/BindingManager) — bind player accounts to Telegram for authentication and notifications
- [`LoginNotify`](https://github.com/newlandpe/LoginNotify) — login notifications dispatched via `BindingManager`
- [`CaptchaLogin`](https://github.com/newlandpe/CaptchaLogin) — login CAPTCHA using maps
- [`LanguageManager`](https://github.com/newlandpe/LanguageManager) — centralized language management plugin
- [`ServerSelector`](https://github.com/newlandpe/ServerSelector) — hotbar server selector and form menu for WaterdogPE transfers
- [`PrometheusExporter`](https://github.com/newlandpe/PrometheusExporter) — Prometheus metrics endpoint for PocketMine-MP
- [`chost-pulse-pocketmine`](https://github.com/newlandpe/chost-pulse-pocketmine) — ChostPulse server monitoring plugin for PocketMine-MP
- [`chost-pulse-bukkit`](https://github.com/newlandpe/chost-pulse-bukkit) — ChostPulse server monitoring plugin for Bukkit/Spigot
- [`AdvancedInventory`](https://github.com/newlandpe/AdvancedInventory) — inventory separation by game mode
- [`WebAuth`](https://github.com/newlandpe/WebAuth) — web-based authentication panel

### Libraries & Virions

- [`libLanguage`](https://github.com/newlandpe/libLanguage) — localization abstraction virion for PocketMine-MP
- [`libAsyncHttp`](https://github.com/newlandpe/libAsyncHttp) — asynchronous HTTP client and lightweight HTTP server virion
- [`php-jwt-virion`](https://github.com/newlandpe/php-jwt-virion) — `firebase/php-jwt` virion wrapper

### Infrastructure & Tooling

- [`chost-pulse-specs`](https://github.com/newlandpe/chost-pulse-specs) — ChostPulse monitoring specification
- [`chost-pulse-worker`](https://github.com/newlandpe/chost-pulse-worker) — serverless backend for ChostPulse
- [`pmmp-phar-action`](https://github.com/newlandpe/pmmp-phar-action) — GitHub Action for building PocketMine-MP PHARs from `.poggit.yml`
- [`newland-rp`](https://github.com/newlandpe/newland-rp) — NewLand Minecraft Bedrock resource pack

## Support & Contributing

- Browse repositories and open issues on [GitHub](https://github.com/newlandpe)
- Reach out via email: [hello@fyennyi.pp.ua](mailto:hello@fyennyi.pp.ua)

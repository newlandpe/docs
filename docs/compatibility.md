# Compatibility Matrix

Overview of runtime requirements, plugin dependencies, and maintenance status across active and notable `newlandpe` repositories.

## Status Legend

| Badge | Meaning |
| --- | --- |
| **Active** | Actively maintained and ready for general use |
| **Experimental** | Active rewrite/port; APIs or configs may change before stable release |
| **PoC / Unmaintained** | Proof-of-concept; **do not** deploy on public production servers |
| **Legacy API** | Targets an older server API (e.g., PocketMine-MP 4.x or XAuth v1.x) |
| **Archived** | Read-only repository replaced by a newer component |

## XAuth Ecosystem

| Project | Runtime / Platform | Status | Notes |
| --- | --- | --- | --- |
| [`xauthd`](https://github.com/newlandpe/xauthd) | Rust binary / Docker (SQLite, MySQL, PostgreSQL; optional Redis) | Active (v2) | Centralized NDJSON-RPC daemon + OAuth2/OIDC HTTP server |
| [`xauth-pmmp`](https://github.com/newlandpe/xauth-pmmp) | PocketMine-MP 5 / Axolotl-PM 5 (no `ext-grpc` needed) | Experimental (v2.0) | Thin client for `xauthd`; replaces v1.x local SQL storage |
| [`xauth-java`](https://github.com/newlandpe/xauth-java) | Paper/Spigot 1.20+ (Java 17+); PNX 3.x / Cloudburst (Java 21+) | Experimental | Paper/Spigot E2E-tested; PNX & Cloudburst not live-tested yet |
| [`xauth-captcha`](https://github.com/newlandpe/xauth-captcha) | Rust library crate | Active | Standalone CAPTCHA generator with 10 bundled TTF fonts |
| [`js-xauthconnect`](https://github.com/newlandpe/js-xauthconnect) | Node.js `>= 20` (ESM, `openid-client` v6) | Active | OIDC / OAuth2 client SDK |
| [`oauth2-xauthconnect`](https://github.com/newlandpe/oauth2-xauthconnect) | PHP (`league/oauth2-client`, `guzzlehttp/guzzle >= 8.2`) | Active | Packagist: `newlandpe/oauth2-xauthconnect` |
| [`xauthconnect-php-demo-client`](https://github.com/newlandpe/xauthconnect-php-demo-client) | PHP + Composer | Reference | Demo uses port `8010` in examples (`xauthd` defaults to `8080`) |
| [`discord-xauth-integration`](https://github.com/newlandpe/discord-xauth-integration) | Node.js `>= 18` + PostgreSQL | Active | Discord Linked Roles bot (requires HTTPS/tunnel for interactions) |
| [`namelessmc-xauthconnect-module`](https://github.com/newlandpe/namelessmc-xauthconnect-module) | NamelessMC `>= 2.2.3` | Active (stale README) | Use `newlandpe/oauth2-xauthconnect` (README mentions old `xauth/` name) |
| [`XAuthConnect`](https://github.com/newlandpe/XAuthConnect) | PocketMine-MP 5 | Archived | Replaced by `xauthd`'s built-in OAuth2/OIDC server |

### XAuth Scope Bridges (PocketMine-MP 5 / Axolotl-PM 5)

All 7 bridges require `xauth-pmmp` v2 and their respective target plugin:

| Repository | Target Plugin | Online / Offline Resolution | Default Scopes |
| --- | --- | --- | --- |
| [`xauth-scope-bedrockeconomy`](https://github.com/newlandpe/xauth-scope-bedrockeconomy) | BedrockEconomy | sync / async | `economy`, `economy:balance`, `economy:position` |
| [`xauth-scope-economyapi`](https://github.com/newlandpe/xauth-scope-economyapi) | EconomyAPI | sync / sync | `economy`, `economy:balance` |
| [`xauth-scope-piggyfactions`](https://github.com/newlandpe/xauth-scope-piggyfactions) | PiggyFactions | sync / sync | `faction`, `faction:power` |
| [`xauth-scope-playedtime`](https://github.com/newlandpe/xauth-scope-playedtime) | PlayedTime | sync / sync | `playtime`, `playtime:seconds` |
| [`xauth-scope-pureperms`](https://github.com/newlandpe/xauth-scope-pureperms) | PurePerms | sync / sync | `ranks`, `rank`, `permissions` |
| [`xauth-scope-ranksystem`](https://github.com/newlandpe/xauth-scope-ranksystem) | RankSystem | sync / async | `ranks`, `rank`, `permissions` |
| [`xauth-scope-simpleeconomy`](https://github.com/newlandpe/xauth-scope-simpleeconomy) | SimpleEconomy | sync / async (rank: sync cache) | `economy`, `economy:balance`, `economy:position` |

!!! warning "Scope name collisions on multi-server networks"
    `PurePerms` and `RankSystem` share identical default scope names (`ranks`, `rank`, `permissions`), and all economy bridges share `economy` / `economy:balance`. Because `xauthd` accepts the **first** non-empty `SCOPE_DATA_RESPONSE`, rename overlapping keys in `config.yml` if both plugins exist on the same network.

## Server Plugins (PocketMine-MP & Bukkit)

| Plugin | Platform / API | Dependencies | Status | Key Notes |
| --- | --- | --- | --- | --- |
| [`BindingManager`](https://github.com/newlandpe/BindingManager) | PMMP `5.0.0` | `softdepend: [XAuth]` | Active | Run Telegram long-polling on **one** server per bot token |
| [`LoginNotify`](https://github.com/newlandpe/LoginNotify) | PMMP `5.0.0` | `depend: [BindingManager]`, `softdepend: [XAuth]` | Active | Falls back to `PlayerLoginEvent` without XAuth |
| [`CaptchaLogin`](https://github.com/newlandpe/CaptchaLogin) | PMMP `5.0.0` | `depend: [ImageOnMap, XAuth]`, PHP `gd` (+ FreeType) | Legacy API | Targets legacy `Luthfi\XAuth` v1.x API, not `xauth-pmmp` v2.0 |
| [`LanguageManager`](https://github.com/newlandpe/LanguageManager) | PMMP `5.0.0` | Bundled `libLanguage` | Active | Global fallback scope for plugins using `libLanguage` |
| [`ServerSelector`](https://github.com/newlandpe/ServerSelector) | PMMP `5.0.0` | `softdepend: [XAuth]`, WaterdogPE | Active | Named targets require WaterdogPE proxy |
| [`PrometheusExporter`](https://github.com/newlandpe/PrometheusExporter) | PMMP `5.19.0` | None | Active | `load: POSTWORLD`; bind `127.0.0.1` or protect port `9100` |
| [`chost-pulse-pocketmine`](https://github.com/newlandpe/chost-pulse-pocketmine) | PMMP `5.30.0` | None | Active | Config in `plugin_data/ChostPulse/config.yml` |
| [`chost-pulse-bukkit`](https://github.com/newlandpe/chost-pulse-bukkit) | Bukkit / Spigot 1.20+ | None | Active | Async heartbeat telemetry for ChostPulse |
| [`AdvancedInventory`](https://github.com/newlandpe/AdvancedInventory) | PMMP `4.0.0` | None | Legacy API | Will **not** load on PMMP 5.x without updating |
| [`WebAuth`](https://github.com/newlandpe/WebAuth) | PMMP `5.0.0` | `pmmp-webserver` virion | PoC / Unmaintained | Do not expose publicly; use `xauthd` + `BindingManager` |

## Libraries, Virions & Tooling

| Project | Type / Target | Status |
| --- | --- | --- |
| [`libLanguage`](https://github.com/newlandpe/libLanguage) | PMMP virion (pure PHP, ICU MessageFormat) | Active |
| [`libAsyncHttp`](https://github.com/newlandpe/libAsyncHttp) | PMMP virion (async client + main-thread HTTP/1.1 server) | Active |
| [`php-jwt-virion`](https://github.com/newlandpe/php-jwt-virion) | PMMP virion (`firebase/php-jwt` wrapper) | Active |
| [`chost-pulse-worker`](https://github.com/newlandpe/chost-pulse-worker) | Hono backend (Cloudflare Workers, Vercel, Netlify) | Active |
| [`chost-pulse-specs`](https://github.com/newlandpe/chost-pulse-specs) | Architecture spec & monorepo reference | Reference (v1 schema) |
| [`pmmp-phar-action`](https://github.com/newlandpe/pmmp-phar-action) | GitHub Action (`.poggit.yml` PHAR builder + PHPStan) | Active |
| [`newland-rp`](https://github.com/newlandpe/newland-rp) | Bedrock resource pack (`1.16.100+`) | Active |

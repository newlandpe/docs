# XAuth Ecosystem

**XAuth v2** is a centralized identity, authentication, and OAuth 2.0 / OpenID Connect suite for distributed Minecraft server networks.

!!! warning "Experimental Software (v2.0)"
    `xauth-pmmp` v2.0 and `xauth-java` are active rewrites designed for `xauthd`. Breaking configuration and API changes may occur before a stable release. Always back up your database before upgrading.

## Architecture Overview

In v2, authentication logic and player credentials live inside **`xauthd`** (Rust), while game server plugins act as thin clients over a single persistent **NDJSON-RPC** TCP socket.

```mermaid
flowchart LR
    P["Player (Bedrock / Java)"] --> G["Game Server Plugin<br/>(xauth-pmmp / xauth-java)"]
    G <-->|"NDJSON-RPC (TCP :50052)"| D["xauthd Core Daemon (Rust)"]
    D --> DB[("SQLite / MySQL / Postgres")]
    D <-->|"Optional Cluster Mode"| R[("Redis Pub/Sub")]
    W["Web Apps / Bots / Forums"] <-->|"OAuth 2.0 / OIDC (HTTP :8080)"| D
    D -.->|"FETCH_SCOPES"| G
```

## Responsibility Split

| Responsibility | `xauthd` (Core Daemon) | Game Plugin (`xauth-pmmp` / `xauth-java`) |
| --- | --- | --- |
| Accounts & password hashes (Bcrypt / Argon2id) | Owner | — |
| Auth flow chains (`register_chain`, `login_chain`) | Orchestrates state machine | Executes delegated steps (e.g., captcha, Telegram 2FA) |
| Brute-force lockouts & IP/username rate limiting | Owner | — |
| TOTP 2FA secrets & verification | Owner | Prompts player via UI/commands |
| Session tokens & IP check (`strict` / `subnet` / `off`) | Issues & validates | Caches locally in `sessions.json` |
| OAuth 2.0 / OIDC, JWKS, consent UI | Owner | Supplies live/offline custom scopes on `FETCH_SCOPES` |
| Inventory, armor, XP, effects, visibility protection | — | Owner |
| Action restrictions, safe spawn teleport, titles/forms | — | Owner |
| GeoIP filtering, WaterdogPE IP/XUID validation | — | Owner |
| Concurrent connection limits (`max_joins_per_ip`) | — | Owner |

## Components

- **Core:** [`xauthd`](daemon/installation.md) — Rust daemon serving NDJSON-RPC (`:50052`) and Axum OAuth2/OIDC HTTP (`:8080`).
- **Game Clients:** [`xauth-pmmp`](clients/pmmp.md) (PocketMine-MP / Axolotl-PM 5) and [`xauth-java`](clients/java.md) (Paper/Spigot, PowerNukkitX, Cloudburst).
- **Dynamic Scopes:** 7 PocketMine-MP bridges exposing economy, ranks, factions, and playtime to `GET /user` — see [Scopes Overview](scopes/index.md).
- **OAuth2 / OIDC Integrations:** [`js-xauthconnect`](oauth2/js-sdk.md), [`oauth2-xauthconnect`](oauth2/php-league.md), [PHP Demo](oauth2/php-demo.md), [Discord Bot](oauth2/discord-bot.md), and [NamelessMC Module](oauth2/namelessmc.md).

!!! note "Archived v1 Components"
    The standalone PocketMine-MP [`XAuthConnect`](https://github.com/newlandpe/XAuthConnect) plugin is archived. Its OAuth 2.0 / OIDC server functionality is now built directly into `xauthd`.

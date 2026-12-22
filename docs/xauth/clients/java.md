# `xauth-java` (Paper/Spigot, PowerNukkitX, Cloudburst)

!!! warning "Experimental Software & Test Status"
    `xauth-java` is the Java port of `xauth-pmmp`. Only the **Paper/Spigot** adapter is currently tested against live servers by automated E2E tests (Spigot 1.20.4; Paper 1.20.4, 1.21.11, 26.1.2). **PowerNukkitX** and **Cloudburst Nukkit** have **not** been live-tested yet.

## Modules & JAR Selection

One Gradle build produces a shared `:common` core plus one adapter JAR per server platform (Gson is shaded and relocated to `com.chernegasergiy.xauth.libs`):

| JAR | Server Platform | Java Version | Notes |
| --- | --- | --- | --- |
| `XAuth-Paper-<version>.jar` | Paper / Spigot 1.20+ | Java 17+ | Bukkit API only; live E2E-tested |
| `XAuth-Nukkit-<version>.jar` | PowerNukkitX 3.x | Java 21+ | Uses `org.powernukkitx` packages (not live-tested yet) |
| `XAuth-Cloudburst-<version>.jar` | Cloudburst Nukkit | Java 21+ | Uses `cn.nukkit` packages (not live-tested yet) |

!!! note "Do not mix Bedrock JARs"
    PowerNukkitX 3 renamed `cn.nukkit` to `org.powernukkitx`. Install `XAuth-Nukkit` for PowerNukkitX and `XAuth-Cloudburst` for Cloudburst Nukkit.

## Installation

1. Download the matching JAR from [Releases](https://github.com/newlandpe/xauth-java/releases) (or build with `./gradlew build`).
2. Drop it into `plugins/`, start once to generate `plugins/XAuth/config.yml`, then stop.
3. Configure the `xauthd` section:

```yaml
xauthd:
  rpc_address: "127.0.0.1:50052"
  server_id: "java-1"
  rpc_secret: "your-shared-secret"
  tls_ca_cert: ""
  request_timeout_seconds: 5
  reconnect_interval_seconds: 5
  auto_login_enabled: true
  auto_complete_unhandled_steps: false
```

4. Firewall port `50052` and ensure `rpc_secret` matches `[network].rpc_secret` in `xauthd.toml`.
5. Start the server. Changes under `xauthd.*` require a full restart.

## Platform Differences Matrix

| Setting | Paper / Spigot | PowerNukkitX | Cloudburst Nukkit |
| --- | --- | --- | --- |
| `protection.protect_player_state` | Inventory, armor, off-hand, potion effects, XP | Inventory, armor, off-hand | Inventory, armor, off-hand |
| `protection.apply_blindness` | Supported | Ignored | Ignored |
| `restrictions.allow_inventory_transaction` | Inventory clicks | Item stack requests | Inventory transactions |
| `forms` | Ignored | Supported | Supported |
| `waterdog-fix` | Ignored | Supported | Supported |
| `geoip` | Blocks before login | Kicks after lookup finishes | Blocks before login |

!!! warning "External GeoIP Lookup"
    GeoIP uses `ip-api.com` lookups. Be aware of external rate limits and privacy implications before enabling `geoip.enabled: true` on high-traffic servers.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/register <password> <confirm>` | Complete the `register` step in `xauthd` | `xauth.command.register` | `true` |
| `/login <password>` | Complete the `password` step in `xauthd` | `xauth.command.login` | `true` |
| `/totp <code>` | Complete the `totp` 2FA step in `xauthd` | `xauth.command.totp` | `true` |
| `/logout` | End the session on `xauthd` and re-enter auth flow | `xauth.command.logout` | `true` |
| `/xauth help` | Show admin subcommands | `xauth.command.admin` | `op` |
| `/xauth lookup <player>` | Query player status (`GetPlayerInfo`) | `xauth.command.admin` | `op` |
| `/xauth forcepasswordchange <player>` | Trigger `ForcePasswordChange` | `xauth.command.admin` | `op` |
| `/xauth status <list\|end> [player]` | Inspect or end an online player's session | `xauth.command.admin` | `op` |
| `/xauth reload` | Reload `config.yml` and refresh visibility | `xauth.command.admin` | `op` |

## Building & Running E2E Tests

Build all adapters:

```bash
./gradlew build
```

Output JARs are written to `paper/build/libs/`, `nukkit/build/libs/`, and `cloudburst/build/libs/`.

Run the mineflayer E2E suite locally (uses ports `25565`, `50052`, `8080`; logs saved to `e2e/work/`):

```bash
./gradlew :paper:build
cd e2e
npm ci
XAUTHD_BIN=/path/to/xauthd/target/release/xauth-core \
XAUTHD_TEMPLATES=/path/to/xauthd/templates \
SERVER_JAR=/path/to/paper-1.21.11.jar \
MINECRAFT_VERSION=1.21.11 \
npm test
```

## Developer Integration

- [Java API & Adapter Events](../developers/java-api.md)
- [Custom Authentication Steps](../developers/custom-steps.md)
- [Client Configuration Reference](config-reference.md)

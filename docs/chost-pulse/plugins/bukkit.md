# ChostPulse Bukkit / Spigot Plugin

Asynchronous telemetry bridge for Bukkit and Spigot servers sending heartbeats to ChostPulse.

- **Repository:** [newlandpe/chost-pulse-bukkit](https://github.com/newlandpe/chost-pulse-bukkit)

## Installation

1. Download `ChostPulse-Bukkit.jar` and place it in `plugins/`.
2. Restart the server to generate `config.yml` and your `sk_live_` token.
3. Set `api_url` to your deployed [`chost-pulse-worker`](../deployment.md) endpoint (`https://your-domain.com/api/heartbeat`).
4. Restart and copy your `srv_pub_` Public ID / badge URLs from startup logs.

## Configuration

```yaml
api_url: "https://your-domain.com/api/heartbeat"
token: "" # Auto-generated on first boot
interval: 60
send-software: true
debug: false
```

Back up your `token` — regenerating it changes the derived `srv_pub_` badge ID.

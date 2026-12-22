# ChostPulse PocketMine-MP Plugin

Non-blocking async heartbeat bridge for PocketMine-MP (`HeartbeatTask` over cURL).

- **Repository:** [newlandpe/chost-pulse-pocketmine](https://github.com/newlandpe/chost-pulse-pocketmine)
- **Requirements:** PocketMine-MP API **`5.30.0+`**

## Installation

1. Drop `ChostPulse.phar` into `plugins/`.
2. Start the server once to generate `plugin_data/ChostPulse/config.yml` and your unique `sk_live_` token.
3. Point `api_url` to your deployed [`chost-pulse-worker`](../deployment.md) endpoint (`https://your-domain.com/api/heartbeat`).
4. Restart the server and copy your `srv_pub_` Public ID from the console logs.

## Configuration (`plugin_data/ChostPulse/config.yml`)

```yaml
token: "sk_live_..." # Auto-generated on first boot — NEVER share or commit!
api_url: "https://your-domain.com/api/heartbeat"
interval: 60         # Seconds between heartbeats
send-software: true  # Include PocketMine-MP name & version
debug: false
```

## Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `chostpulse.admin` | `op` | Declared in `plugin.yml` (no in-game commands are registered yet). |

## Important Notes

- **Back up `config.yml`:** Deleting or regenerating `token` derives a **new** `srv_pub_` ID, breaking all previously embedded README badges.
- **Console badge URL note:** Current `Main::displayBadgeUrls()` prints placeholder domain `https://your-domain.com/api/badge?...` — replace the hostname with your worker domain when embedding badges.

# ChostPulse HTTP API Reference

Canonical v2 API served by [`chost-pulse-worker`](https://github.com/newlandpe/chost-pulse-worker).

!!! note "Schema drift vs `chost-pulse-specs`"
    The older `chost-pulse-specs` document uses `max_players` and omits `heartbeatIntervalSec` / `version`. Live `chost-pulse-worker` and both plugins use **`maxPlayers`**, **`version`**, and **`heartbeatIntervalSec`**.

## `POST /api/heartbeat`

Records server telemetry under `srv_pub_<12 hex>` with a 300s KV TTL.

```json
{
  "token": "sk_live_550e8400-e29b-41d4-a716-446655440000",
  "data": {
    "status": "online",
    "players": 15,
    "maxPlayers": 100,
    "tps": 19.8,
    "software": "PocketMine-MP 5.30.0",
    "version": "1.21.50",
    "heartbeatIntervalSec": 60
  }
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `token` | Yes | `sk_live_` + UUID v4 |
| `data.status` | Yes | `"online"`, `"offline"`, `"maintenance"` |
| `data.players` | Yes | Current online players |
| `data.maxPlayers` | Yes | Max player slots |
| `data.tps` | Yes | Server TPS |
| `data.version` | Yes | Game / protocol version |
| `data.software` | No | Server engine string (hidden when `send-software: false`) |
| `data.heartbeatIntervalSec` | No | Used for dynamic offline timeout: `max(60s, min(300s, interval × 2))` |

**`200 OK`:**

```json
{ "success": true, "publicId": "srv_pub_a1b2c3d4e5f6", "message": "Heartbeat recorded successfully" }
```

## `GET /api/badge`

Returns `image/svg+xml` with `Cache-Control: public, max-age=<cacheSeconds>`. See [Badges Reference](badges.md) for all query parameters.

## `GET /health`

```json
{ "status": "ok", "timestamp": 1738580400000 }
```

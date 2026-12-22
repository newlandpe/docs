# ChostPulse

Decentralized, stateless push-model monitoring for Minecraft servers generating live SVG status badges without a user database.

## Architecture

```mermaid
flowchart LR
    S["Minecraft Server<br/>(PMMP / Bukkit)"] -->|"POST /api/heartbeat<br/>(sk_live_ token)"| W["chost-pulse-worker<br/>(Cloudflare / Vercel / Netlify)"]
    W -->|"SHA-256 -> srv_pub_ id"| KV[("KV / Redis / Blobs<br/>(300s TTL)")]
    U["GitHub README / Website"] -->|"GET /api/badge?id=srv_pub_..."| W
    W -->|"SVG (badge-maker)"| U
```

- **Write key (`sk_live_<uuidv4>`):** Generated locally on first plugin boot, never shared, used exclusively to submit heartbeats.
- **Read key (`srv_pub_<12 hex>`):** Derived via `SHA-256(uuid)`, safe to embed publicly in badge URLs.
- **Auto-expiry:** Records expire after 300s (5 min) and use dynamic stale detection (`max(60s, min(300s, heartbeatIntervalSec × 2))`).

## Components

- **Serverless Backend:** [`chost-pulse-worker`](https://github.com/newlandpe/chost-pulse-worker) (Hono app for Cloudflare Workers, Vercel, Netlify) — see [Deployment](deployment.md).
- **Plugins:** [PocketMine-MP (`5.30.0+`)](plugins/pocketmine.md) and [Bukkit / Spigot](plugins/bukkit.md).
- **Historical Spec:** [`chost-pulse-specs`](https://github.com/newlandpe/chost-pulse-specs) (see schema drift note in [API Reference](api.md)).

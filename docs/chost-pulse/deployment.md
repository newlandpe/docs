# Deploying `chost-pulse-worker`

Requires **Node.js 20+** and an account on Cloudflare, Vercel, or Netlify.

```bash
git clone https://github.com/newlandpe/chost-pulse-worker.git
cd chost-pulse-worker
npm install
```

## Platform Comparison

| Feature | Cloudflare Workers | Vercel | Netlify |
| --- | --- | --- | --- |
| Edge locations | 300+ | 100+ | 100+ |
| Cold start | `< 1 ms` | `~50 ms` | `~50 ms` |
| Storage | Cloudflare KV (`PULSE_KV`) | Redis (`REDIS_URL` / Upstash) | Netlify Blobs (auto) |
| Free tier | 100k req/day (check KV write limits!) | 100k/month | 125k/month |

## Deploy

=== "Cloudflare Workers (Recommended)"
    1. Create KV namespace:
       ```bash
       wrangler kv:namespace create PULSE_KV
       ```
    2. Put the returned ID into `wrangler.toml`:
       ```toml
       name = "chost-pulse-worker"
       main = "src/platforms/cloudflare.ts"
       compatibility_date = "2024-09-23"

       [[kv_namespaces]]
       binding = "PULSE_KV"
       id = "your-kv-namespace-id"
       ```
    3. Deploy:
       ```bash
       npx wrangler deploy
       ```

    !!! warning "KV free-tier write limit"
        Cloudflare KV free tier caps writes (~1,000/day). A server sending heartbeats every 60s performs **1,440 writes/day**. Increase `interval` in the plugin config (e.g., `120`–`180`s, keeping stale timeout below `300s`) or upgrade to Workers Paid.

=== "Vercel"
    1. Provision a Redis instance (Vercel Storage / Upstash) and copy `REDIS_URL` (use `rediss://` for TLS).
    2. Set `REDIS_URL` in Vercel environment variables.
    3. Deploy:
       ```bash
       npm run build:bundle
       npx vercel deploy --prod
       ```

=== "Netlify"
    ```bash
    netlify login
    netlify init
    netlify deploy --prod
    ```
    Netlify Blobs are configured automatically.

## Verify Deployment

```bash
curl https://your-domain.com/health

curl -X POST https://your-domain.com/api/heartbeat \
  -H "Content-Type: application/json" \
  -d '{
    "token": "sk_live_550e8400-e29b-41d4-a716-446655440000",
    "data": {
      "status": "online",
      "players": 10,
      "maxPlayers": 50,
      "tps": 20.0,
      "version": "1.21.50"
    }
  }'

curl "https://your-domain.com/api/badge?id=srv_pub_xxx&type=status"
```

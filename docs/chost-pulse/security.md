# ChostPulse Security & Privacy

## Write vs Read Key Separation

1. `sk_live_<uuidv4>` is generated locally on the game server and sent only in `POST /api/heartbeat`.
2. The worker strips `sk_live_`, computes `SHA-256(uuid)`, takes the first 12 hex characters, and prepends `srv_pub_`.
3. Public badges only ever expose `srv_pub_...`, which cannot be reversed to forge heartbeats.

## Privacy & Retention

- Only server telemetry (`status`, `players`, `maxPlayers`, `tps`, `version`, optional `software`) is stored.
- Records auto-expire after **300 seconds** (5 minutes) — no historical database or PII/IP logs.
- Set `send-software: false` in the plugin config if you prefer not to publish server software/version strings.

## Self-Hosting Recommendations

- **Rate limiting:** `chost-pulse-worker` does not implement built-in rate limiting — enable platform WAF/rate limiting rules if exposed publicly.
- **Keep `sk_live_` secret:** Never commit `config.yml` or paste tokens into public logs/issues.
- **HTTPS only:** Always serve `api_url` over HTTPS (enabled by default on Cloudflare/Vercel/Netlify).

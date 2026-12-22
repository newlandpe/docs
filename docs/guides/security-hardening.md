# Security Hardening Checklist

Practical security baseline for running `xauthd`, game server plugins, and telemetry endpoints in production.

## 1. Lock Down Internal Ports

| Port | Service | Exposure Rule |
| --- | --- | --- |
| `50052` | `xauthd` NDJSON-RPC | **Never expose publicly.** Bind `127.0.0.1` or firewall strictly to trusted game server IPs. |
| `8080` | `xauthd` Axum HTTP (OAuth2/OIDC) | Bind `127.0.0.1:8080` behind an HTTPS reverse proxy (Nginx, Caddy, Traefik). |
| `9100` | `PrometheusExporter` `/metrics` | Unauthenticated — bind `127.0.0.1` or restrict to your Prometheus host / VPN. |

## 2. Secrets & Transport Security

- **Replace `[jwt].secret`** in `xauthd.toml` with a high-entropy random string (do not keep the example value).
- **Set `[network].rpc_secret`** in `xauthd.toml` and match it in every game server's `xauthd.rpc_secret`.
- **Protect cross-host RPC links:** Because `xauthd` does not terminate TLS natively in `xauthd.toml`, place cross-host NDJSON-RPC traffic over a private VPN (WireGuard) or TLS proxy (e.g., `stunnel` / Caddy L4) and point `xauthd.tls_ca_cert` to your CA bundle where supported.
- **Back up `private_key.pem`** (`[jwt].rsa_private_key_path`) — losing or rotating it invalidates existing `id_token` verification against `/jwks`.
- **Never commit secrets:** Keep `xauthd.toml`, `BindingManager/config.yml` (`telegram-token`), and `ChostPulse/config.yml` (`sk_live_...`) out of Git.

## 3. Reverse Proxy for OAuth 2.0 / OIDC (Caddy Example)

```caddyfile
auth.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

Match `[web].issuer_url = "https://auth.example.com"` in `xauthd.toml`. Never enable `allowInsecureRequests` in production `js-xauthconnect` configs.

## 4. Rate Limiting & Account Protection

- Keep `[rate_limit].enabled = true` in `xauthd.toml`.
- Keep `[security].max_failed_attempts` (default `5`) and `session_ip_check = "strict"` (or `"subnet"` if mobile players change IPs frequently).
- Leave `xauthd.auto_complete_unhandled_steps: false` on game servers so misconfigured custom steps fail closed.
- Do **not** deploy `WebAuth` (PoC) on internet-facing servers.

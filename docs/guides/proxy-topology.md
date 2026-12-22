# Multi-Server & Proxy Topologies

Guidelines for running NewLand Games plugins behind **WaterdogPE** (Bedrock) and multi-backend networks.

## Network Layout

```mermaid
flowchart TB
    P["Players"] --> WD["WaterdogPE Proxy"]
    WD --> L["lobby-1 (Entry)"]
    WD --> S["survival-1 (Backend)"]
    L <-->|"NDJSON-RPC :50052"| D["xauthd"]
    S <-->|"NDJSON-RPC :50052"| D
    L -->|"Long-polling (SINGLE instance!)"| TG["Telegram Bot API"]
    L --> DB[("MySQL (BindingManager)")]
    S --> DB
```

## Critical Multi-Server Rules

1. **Unique `server_id`:** Every `xauth-pmmp` / `xauth-java` instance needs a distinct `xauthd.server_id` (e.g., `lobby-1`, `survival-1`).
2. **WaterdogPE IP & XUID forwarding (`waterdog-fix`):**
   - Enable `waterdog-fix.enabled: true` on `xauth-pmmp`, PowerNukkitX, and Cloudburst backends.
   - Set `waterdog-fix.waterdog-bind-address` to the proxy's real IP and enable `force-players-to-waterdog: true` once verified so players cannot bypass the proxy.
   - Without proper IP forwarding, `ip_limits.max_joins_per_ip`, `session_ip_check`, `rate_limit`, and `CaptchaLogin`'s `on_ip_change` see every player as coming from the proxy IP.
3. **`BindingManager` long-polling:**
   - Run Telegram bot long-polling (`getUpdates`) on **only one** server per bot token (normally `lobby-1`).
   - Switch `database.type` to `mysql` if other backend servers need to read bindings.
4. **`LoginNotify` placement:**
   - Keep `notify.auto: false` (or install `LoginNotify` on `lobby-1` only) to avoid sending players duplicate Telegram alerts on every server transfer.
5. **Dynamic scope collisions:**
   - `xauthd` uses the **first** non-empty `SCOPE_DATA_RESPONSE`. Rename overlapping scope keys in `config.yml` when running multiple economy bridges or both `PurePerms` and `RankSystem`.
6. **`ServerSelector` targets:**
   - Set `servers[].address` to exact backend server names declared in WaterdogPE's `config.yml`.
7. **Database backend for `xauthd`:**
   - Prefer PostgreSQL or MySQL over SQLite whenever multiple servers share one `xauthd` daemon.

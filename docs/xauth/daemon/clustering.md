# Cluster Mode (Horizontal Scaling)

By default, `xauthd` runs in **standalone mode**, keeping active NDJSON-RPC sockets and pushed commands in memory. For large networks or high availability, run multiple `xauthd` replicas behind a TCP/HTTP load balancer (HAProxy, Nginx, or Kubernetes Ingress) with Redis Pub/Sub enabled.

## Enabling Cluster Mode

```toml
[database]
url = "postgres://user:password@db.internal/xauth"

[redis]
enabled = true
url = "redis://127.0.0.1:6379/"
```

When `[redis].enabled = true`, `xauthd` broadcasts pushed commands — such as `KICK_PLAYER`, `REQUIRE_REAUTH`, and dynamic `FETCH_SCOPES` requests — through Redis Pub/Sub (`MessageBus`). This ensures an HTTP `GET /user` handled by replica A can still resolve scopes from a game server connected to replica B.

## Replica Consistency Checklist

Every `xauthd` instance in the cluster **must** share:

1. **Database:** PostgreSQL or MySQL (do **not** use SQLite across multiple replicas).
2. **Redis:** Same `[redis].url` endpoint.
3. **`[jwt].secret`:** Identical symmetric secret so `flow_token` and internal session tokens verify on any replica.
4. **`[jwt].rsa_private_key_path`:** Identical PKCS#8 RSA private key so `id_token` signatures match `/jwks` regardless of which replica signs or serves discovery.
5. **`[network].rpc_secret`:** Identical shared secret accepted by all replicas.
6. **`[web].issuer_url`:** Same public base URL across all nodes.

## Topology

```mermaid
flowchart TB
    G1["lobby-1"] --> LB_RPC["TCP LB (:50052)"]
    G2["survival-1"] --> LB_RPC
    W["Web / Bots"] --> LB_HTTP["HTTPS Proxy / LB (:443 -> :8080)"]
    LB_RPC --> D1["xauthd #1"]
    LB_RPC --> D2["xauthd #2"]
    LB_HTTP --> D1
    LB_HTTP --> D2
    D1 <--> R[("Redis Pub/Sub")]
    D2 <--> R
    D1 --> DB[("PostgreSQL / MySQL")]
    D2 --> DB
```

# Dynamic OAuth 2.0 Scopes (`xauth-scope-*`)

When a web app or bot calls `GET /user` on `xauthd` with custom scopes in its Bearer access token (for example `economy:balance` or `ranks`), `xauthd` performs **Dynamic Scope Resolution** over NDJSON-RPC.

```mermaid
sequenceDiagram
    participant App as OAuth2 Client
    participant D as xauthd (:8080)
    participant G1 as lobby-1
    participant G2 as survival-1

    App->>D: GET /user (Bearer token with scopes)
    D->>G1: FETCH_SCOPES {request_id, scopes}
    D->>G2: FETCH_SCOPES {request_id, scopes}
    Note over D: 3s timeout (plugin timeout: 2.5s)
    G1-->>D: (no matching scopes — omits response)
    G2-->>D: SCOPE_DATA_RESPONSE {request_id, data}
    D-->>App: 200 OK {sub, preferred_username, name, ...data}
```

## Multi-Server Rules & Collisions

1. **First non-empty response wins:** `xauthd` completes on the first non-empty `SCOPE_DATA_RESPONSE` matching `request_id`.
2. **Omit empty answers:** Game servers that resolve none of the requested scopes **must not** send an empty `SCOPE_DATA_RESPONSE` (handled automatically by `ScopePlugin`).
3. **Timeout budget:** Plugins enforce a **2.5s** deadline so answers fit inside `xauthd`'s **3s** HTTP wait.
4. **Watch for overlapping defaults:**
    - All economy bridges default to `economy` / `economy:balance` (and `economy:position` on BedrockEconomy & SimpleEconomy).
    - Both `PurePerms` and `RankSystem` default to `ranks`, `rank`, `permissions`.
    - If two conflicting bridges run on the same network, rename keys in `config.yml` (for example `survival:economy` and `lobby:ranks`).

## Available Scope Bridges (PocketMine-MP 5 / Axolotl-PM 5)

| Bridge | Target Plugin | Online / Offline Resolution | Default Scopes |
| --- | --- | --- | --- |
| [`XAuthBedrockEconomy`](bedrockeconomy.md) | BedrockEconomy | sync / async | `economy`, `economy:balance`, `economy:position` |
| [`XAuthEconomyAPI`](economyapi.md) | EconomyAPI | sync / sync | `economy`, `economy:balance` |
| [`XAuthPiggyFactions`](piggyfactions.md) | PiggyFactions | sync / sync | `faction`, `faction:power` |
| [`XAuthPlayedTime`](playedtime.md) | PlayedTime | sync / sync | `playtime`, `playtime:seconds` |
| [`XAuthPurePerms`](pureperms.md) | PurePerms | sync / sync | `ranks`, `rank`, `permissions` |
| [`XAuthRankSystem`](ranksystem.md) | RankSystem | sync / async | `ranks`, `rank`, `permissions` |
| [`XAuthSimpleEconomy`](simpleeconomy.md) | SimpleEconomy | sync / async (rank: sync cache) | `economy`, `economy:balance`, `economy:position` |

## Example `GET /user` Response

```json
{
  "sub": "Steve",
  "preferred_username": "Steve",
  "name": "Steve",
  "economy:balance": 1500.5,
  "ranks": {
    "group": "VIP",
    "alias": "vip",
    "expires_at": null
  }
}
```

## Build Your Own Bridge

See [Custom Dynamic Scopes (`ScopePlugin`)](../developers/custom-scopes.md).

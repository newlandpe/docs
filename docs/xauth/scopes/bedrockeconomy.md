# XAuthBedrockEconomy

Bridge plugin exposing [BedrockEconomy](https://github.com/cooldogepm/BedrockEconomy) balances and leaderboard positions to `xauthd` `GET /user` responses.

- **Repository:** [newlandpe/xauth-scope-bedrockeconomy](https://github.com/newlandpe/xauth-scope-bedrockeconomy)
- **Requirements:** PocketMine-MP API `5.0.0` (incl. Axolotl-PM), `XAuth` v2 (`FetchScopesEvent`), `BedrockEconomy` (PM5 branch)
- **Resolution:** Online players served synchronously from `GlobalCache::ONLINE()`; offline players fetched asynchronously via a single shared `BedrockEconomyAPI::CLOSURE()->get()` query per event.

## Supported Scopes

| Config Key | Default Scope | Type | Description |
| --- | --- | --- | --- |
| `economy` | `economy` | `object` | Snapshot: `balance`, `amount`, `decimals`, `formatted`, `position`, `currency` (`name`, `code`, `symbol`). |
| `balance` | `economy:balance` | `float` | Player balance including decimals when enabled in BedrockEconomy. |
| `position` | `economy:position` | `int` | Player leaderboard rank position. |

If BedrockEconomy is not ready or the player has no account record, the requested scopes are omitted.

## Configuration

`plugin_data/XAuthBedrockEconomy/config.yml`:

```yaml
scopes:
  economy:
    enabled: true
    name: "economy"
  balance:
    enabled: true
    name: "economy:balance"
  position:
    enabled: true
    name: "economy:position"
```

## Installation

1. Ensure `XAuth` and `BedrockEconomy` are installed.
2. Place `XAuthBedrockEconomy.phar` in `plugins/`.
3. Restart and adjust `config.yml` if renaming scopes to avoid multi-server collisions.
4. Request the configured scope names from your OAuth 2.0 client.

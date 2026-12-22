# XAuthSimpleEconomy

Bridge plugin exposing [SimpleEconomy](https://github.com/AxolotlBucketLabs/SimpleEconomy) balances, formatted currency amounts, and leaderboard positions to `xauthd` `GET /user` responses.

- **Repository:** [newlandpe/xauth-scope-simpleeconomy](https://github.com/newlandpe/xauth-scope-simpleeconomy)
- **Requirements:** PocketMine-MP API `5.0.0` (incl. Axolotl-PM), `XAuth` v2 (`FetchScopesEvent`), `SimpleEconomy`
- **Resolution:** Online players served synchronously via `getMoney()`; offline players fetched asynchronously via a single shared `getMoneyAsync()` call per event. Leaderboard position is read synchronously from the in-memory balance cache via `getPlayerRank()`.

## Supported Scopes

| Config Key | Default Scope | Type | Description |
| --- | --- | --- | --- |
| `economy` | `economy` | `object` | Snapshot containing `balance` (`int`), `formatted` (`string`), `position` (`?int`), and `currency` (`{symbol}`). |
| `balance` | `economy:balance` | `int` | Raw player balance as an integer. |
| `position` | `economy:position` | `int` | Player leaderboard rank position from the balance cache. |

If the player has no recorded balance (or is absent from the balance cache for `position`), the corresponding scopes are omitted.

## Configuration

`plugin_data/XAuthSimpleEconomy/config.yml`:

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

1. Ensure `XAuth` and `SimpleEconomy` are installed.
2. Place `XAuthSimpleEconomy.phar` in `plugins/`.
3. Restart and adjust `config.yml` if renaming scopes to avoid multi-server collisions.
4. Request the matching scope names from your OAuth 2.0 client.

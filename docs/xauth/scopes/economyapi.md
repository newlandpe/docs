# XAuthEconomyAPI

Bridge plugin exposing [EconomyAPI](https://github.com/ACM-PocketMine-MP/EconomyAPI) player balances to `xauthd` `GET /user` responses.

- **Repository:** [newlandpe/xauth-scope-economyapi](https://github.com/newlandpe/xauth-scope-economyapi)
- **Requirements:** PocketMine-MP API `5.0.0` (incl. Axolotl-PM), `XAuth` v2 (`FetchScopesEvent`), `EconomyAPI` (PM5)
- **Resolution:** Online and offline players served synchronously via `EconomyAPI::getInstance()->myMoney()`.

## Supported Scopes

| Config Key | Default Scope | Type | Description |
| --- | --- | --- | --- |
| `economy` | `economy` | `object` | Object containing `balance` (`float`), `currency` (`string`), and `formatted` (`string`). |
| `balance` | `economy:balance` | `float` | Player balance as a floating-point number. |

If the player has no EconomyAPI account, requested scopes are omitted.

## Configuration

`plugin_data/XAuthEconomyAPI/config.yml`:

```yaml
scopes:
  economy:
    enabled: true
    name: "economy"
  balance:
    enabled: true
    name: "economy:balance"
```

## Installation

1. Ensure `XAuth` and `EconomyAPI` are installed.
2. Place `XAuthEconomyAPI.phar` in `plugins/`.
3. Restart and adjust `config.yml` if needed (especially if another economy bridge exists on the same network).
4. Request the matching scope names from your OAuth 2.0 client.

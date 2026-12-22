# XAuthRankSystem

Bridge plugin exposing [RankSystem](https://github.com/IvanCraft623/RankSystem) hierarchies, temporary rank expirations, and effective permissions to `xauthd` `GET /user` responses.

- **Repository:** [newlandpe/xauth-scope-ranksystem](https://github.com/newlandpe/xauth-scope-ranksystem)
- **Requirements:** PocketMine-MP API `5.0.0` (incl. Axolotl-PM), `XAuth` v2 (`FetchScopesEvent`), `RankSystem` (PM5 branch)
- **Resolution:** Online players served synchronously; offline players initialized asynchronously via `Session::onInitialize()`.

!!! warning "Shares default scope names with XAuthPurePerms"
    Both `XAuthRankSystem` and `XAuthPurePerms` default to `ranks`, `rank`, and `permissions`. Rename keys in `config.yml` if both plugins run in the same `xauthd` network.

## Supported Scopes

| Config Key | Default Scope | Type | Description |
| --- | --- | --- | --- |
| `ranks` | `ranks` | `object` | Object containing `highest_rank` (`string`) and `ranks` (list of `{name, temporary, expires_at}`). |
| `rank` | `rank` | `string` | Name of the player's highest rank. |
| `permissions` | `permissions` | `list<string>` | Deduplicated list of effective RankSystem permissions. |

## Configuration

`plugin_data/XAuthRankSystem/config.yml`:

```yaml
scopes:
  ranks:
    enabled: true
    name: "ranks"
  rank:
    enabled: true
    name: "rank"
  permissions:
    enabled: true
    name: "permissions"
```

## Installation

1. Ensure `XAuth` and `RankSystem` are installed.
2. Place `XAuthRankSystem.phar` in `plugins/`.
3. Restart and customize `config.yml` if needed.
4. Request the matching scope names from your OAuth 2.0 client.

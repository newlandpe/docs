# XAuthPurePerms

Bridge plugin exposing [PurePerms](https://github.com/AxolotlBucketLabs/PurePerms) groups and effective permissions to `xauthd` `GET /user` responses.

- **Repository:** [newlandpe/xauth-scope-pureperms](https://github.com/newlandpe/xauth-scope-pureperms)
- **Requirements:** PocketMine-MP API `5.0.0` (incl. Axolotl-PM), `XAuth` v2 (`FetchScopesEvent`), `PurePerms` (PM5)
- **Resolution:** Online and offline players served synchronously using exact resolution (`getOfflinePlayer()` instead of prefix matching).

!!! warning "Shares default scope names with XAuthRankSystem"
    Both `XAuthPurePerms` and `XAuthRankSystem` default to `ranks`, `rank`, and `permissions`. Rename keys in `config.yml` if both plugins run in the same `xauthd` network.

## Supported Scopes

| Config Key | Default Scope | Type | Description |
| --- | --- | --- | --- |
| `ranks` | `ranks` | `object` | Object containing `group` (`string`), `alias` (`string`), and `expires_at` (`?int`). |
| `rank` | `rank` | `string` | Name of the player's PurePerms group. |
| `permissions` | `permissions` | `list<string>` | Deduplicated list of effective group and user permissions. |

## Configuration

`plugin_data/XAuthPurePerms/config.yml`:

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

1. Ensure `XAuth` and `PurePerms` are installed.
2. Place `XAuthPurePerms.phar` in `plugins/`.
3. Restart and customize `config.yml` if needed.
4. Request the matching scope names from your OAuth 2.0 client.

# XAuthPiggyFactions

Bridge plugin exposing [PiggyFactions](https://github.com/DaPigGuy/PiggyFactions) membership, faction metadata, and player power to `xauthd` `GET /user` responses.

- **Repository:** [newlandpe/xauth-scope-piggyfactions](https://github.com/newlandpe/xauth-scope-piggyfactions)
- **Requirements:** PocketMine-MP API `5.0.0` (incl. Axolotl-PM), `XAuth` v2 (`FetchScopesEvent`), `PiggyFactions` (PM5)
- **Resolution:** Online and offline players served synchronously via `PlayerManager`.

## Supported Scopes

| Config Key | Default Scope | Type | Description |
| --- | --- | --- | --- |
| `faction` | `faction` | `object` | Faction snapshot (`id`, `name`, `description`, `role`, `power`, `max_power`, `member_count`, `online_member_count`). Omitted if the player is not in a faction. |
| `power` | `faction:power` | `object` | Player power values (`power`, `max_power`). Returned even if the player has no faction. |

## Configuration

`plugin_data/XAuthPiggyFactions/config.yml`:

```yaml
scopes:
  faction:
    enabled: true
    name: "faction"
  power:
    enabled: true
    name: "faction:power"
```

## Installation

1. Ensure `XAuth` and `PiggyFactions` are installed.
2. Place `XAuthPiggyFactions.phar` in `plugins/`.
3. Restart and customize `config.yml` if needed.
4. Request the matching scope names from your OAuth 2.0 client.

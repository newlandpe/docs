# XAuthPlayedTime

Bridge plugin exposing [PlayedTime](https://github.com/supercrafter333/PlayedTime) total and session playtime to `xauthd` `GET /user` responses.

- **Repository:** [newlandpe/xauth-scope-playedtime](https://github.com/newlandpe/xauth-scope-playedtime)
- **Requirements:** PocketMine-MP API `5.0.0` (incl. Axolotl-PM), `XAuth` v2 (`FetchScopesEvent`), `PlayedTime` (PM5)
- **Resolution:** Online players (including live `session_seconds`) and offline players served synchronously via `PlayedTimeManager`.

## Supported Scopes

| Config Key | Default Scope | Type | Description |
| --- | --- | --- | --- |
| `playtime` | `playtime` | `object` | Playtime snapshot: `total_seconds`, `formatted`, `breakdown` (`years`, `months`, `days`, `hours`, `minutes`, `seconds`), `session_seconds` (`?int`). |
| `seconds` | `playtime:seconds` | `int` | Total played time in seconds. |

If the player has no recorded playtime yet, requested scopes are omitted.

## Configuration

`plugin_data/XAuthPlayedTime/config.yml`:

```yaml
scopes:
  playtime:
    enabled: true
    name: "playtime"
  seconds:
    enabled: true
    name: "playtime:seconds"
```

## Installation

1. Ensure `XAuth` and `PlayedTime` are installed.
2. Place `XAuthPlayedTime.phar` in `plugins/`.
3. Restart and customize `config.yml` if needed.
4. Request the matching scope names from your OAuth 2.0 client.

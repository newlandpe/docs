# AdvancedInventory

Separates player inventories, armor, off-hand items, and status effects by world and/or gamemode.

- **Repository:** [newlandpe/AdvancedInventory](https://github.com/newlandpe/AdvancedInventory)

!!! danger "PocketMine-MP API `4.0.0` only"
    `plugin.yml` targets **API `4.0.0`**. It will **not** load on PocketMine-MP 5.x servers without an update.

## Configuration

`plugin_data/AdvancedInventory/config.yml`:

| Key | Default | Description |
| --- | --- | --- |
| `enabled-worlds` | `["creative-world", "plots"]` | Worlds with isolated inventories. All other worlds share `default-world-name`. |
| `use-gamemode-separation-in-worlds` | `true` | Hybrid mode: also split by gamemode inside `enabled-worlds`. |
| `default-world-name` | `"world"` | World name holding the shared/global inventory. |
| `separate-inventory` | `true` | Isolate main inventory contents. |
| `separate-armor` | `true` | Isolate armor slots. |
| `separate-offhand` | `true` | Isolate off-hand slot. |
| `separate-effects` | `true` | Isolate potion/status effects. |
| `sound-on-change` | `"pop"` | Sound played on switch (`pop`, `anvil_break`, `anvil_use`, `chest_open`, `chest_close`, `ender_chest_open`, `ender_chest_close`, `explode`, `ghast_shoot`, `note`, `xp_collect`, `xp_levelup`, or `""` to disable). |

## Operational Safety Tips

- Match `default-world-name` exactly to your server's primary survival world name.
- Leave linked survival worlds (e.g., Nether/End) **out** of `enabled-worlds` so players keep their survival gear across dimensions.
- Back up player data before enabling or changing separation modes on a live server.

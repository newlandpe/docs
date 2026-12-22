# ServerSelector

Lobby plugin providing an NBT-tagged hotbar selector item and SimpleForm menu to transfer players across WaterdogPE backend servers, with optional XAuth v2 integration.

- **Repository:** [newlandpe/ServerSelector](https://github.com/newlandpe/ServerSelector)
- **Requirements:** PocketMine-MP API `5.0.0`, optional `XAuth` v2 (`softdepend`), **WaterdogPE** (required for named backend targets)

## How It Works with XAuth v2

When `XAuth` is installed, `ServerSelector` waits for `PlayerAuthenticateEvent` before placing the selector item in the player's hotbar (and checks auth status on respawn), preventing unauthenticated players from transferring before logging in.

## Configuration

`plugin_data/ServerSelector/config.yml`:

```yaml
item:
  id: "compass"          # PMMP StringToItemParser item name
  slot: 4                # Hotbar slot (0–8)
  name: "§r§b§lServer Selector"
  lore:
    - "§r§7Tap to choose a server"
  lock-inventory: true   # Prevents non-creative players from dropping/moving the item

form:
  title: "§lSelect Server"
  content: "§7Choose a server to join:"

messages:
  transferring: "§aConnecting to §f{server}§a..."
  command-only-in-game: "§cThis command can only be used in-game."

servers:
  - name: "Survival"
    subtitle: "§7Main survival realm"
    address: "survival-1" # Exact server name from WaterdogPE config.yml
    port: 19132
    image: "textures/items/diamond_sword" # Bedrock texture path or https:// URL
```

## Commands & Permissions

| Command | Aliases | Permission | Default | Description |
| --- | --- | --- | --- | --- |
| `/servers` | `/server` | `serverselector.command.servers` | `true` | Open the server selector form. |

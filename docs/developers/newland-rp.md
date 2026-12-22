# `newland-rp` (Bedrock Resource Pack)

Minecraft Bedrock Edition resource pack (`Fyennyi Survival`, `v0.1.0`, format v2, min engine `1.16.100`) featuring rank badges, HUD icons, chat emojis, and UI overrides.

- **Repository:** [newlandpe/newland-rp](https://github.com/newlandpe/newland-rp)
- **Header UUID:** `046657ce-9023-43c6-ad54-c594107b9674`
- **Module UUID:** `d211c341-2bc4-4294-a499-b6a9fa2fb997`

## Rank Badges (`font/glyph_E8.png`, `U+E800`–`U+E812`)

!!! tip "Always prefix with `§f` (or `&f`)"
    Bedrock Edition tints font glyphs with the active chat color. Always put `§f` (or `&f` in PureChat) immediately before a rank badge or emoji so its pixel-art colors render accurately.

| Codepoint | PHP Escape | Rank | Codepoint | PHP Escape | Rank |
| --- | --- | --- | --- | --- | --- |
| `U+E800` | `\u{E800}` | `Player` | `U+E80A` | `\u{E80A}` | `Cake` |
| `U+E801` | `\u{E801}` | `Grass` | `U+E80B` | `\u{E80B}` | `Pie` |
| `U+E802` | `\u{E802}` | `Flower` | `U+E80C` | `\u{E80C}` | `YouTuber` |
| `U+E803` | `\u{E803}` | `Berry` | `U+E80D` | `\u{E80D}` | `YouTuber+` |
| `U+E804` | `\u{E804}` | `Jam` | `U+E80E` | `\u{E80E}` | `Moderator` |
| `U+E805` | `\u{E805}` | `Bee` | `U+E80F` | `\u{E80F}` | `Helper` |
| `U+E806` | `\u{E806}` | `Nectar` | `U+E810` | `\u{E810}` | `Developer` |
| `U+E807` | `\u{E807}` | `Honey` | `U+E811` | `\u{E811}` | `Builder` |
| `U+E808` | `\u{E808}` | `Wax` | `U+E812` | `\u{E812}` | `Owner` |
| `U+E809` | `\u{E809}` | `Flour` | | | |

## HUD Icons & Chat Emojis (`font/glyph_E1.png`)

- **HUD & utility icons (`U+E100`–`U+E10E`):** e.g., `U+E102` (coin), `U+E103` (player), `U+E107` (star), `U+E10C` (heart).
- **Chat emojis (`U+E150`–`U+E17F`):** 48 custom chat reactions and emotes.

## Installation

=== "PocketMine-MP / Axolotl-PM"
    Copy `newland-rp.zip` into `resource_packs/` and configure `resource_packs/resource_packs.yml`:
    ```yaml
    force_resources: true
    resource_stack:
      - newland-rp.zip
    ```

=== "WaterdogPE"
    Copy `newland-rp.zip` into `packs/` and enable in `config.yml`:
    ```yaml
    enable_packs: true
    force_server_packs: true
    ```

## Reproducible Local Build

```bash
python3 scripts/validate.py
python3 scripts/build.py
```

Outputs `build/newland-rp.mcpack`, `build/newland-rp.zip`, and `build/SHA256SUMS.txt`. Override archive timestamp via `SOURCE_DATE_EPOCH`.

!!! note "Client caching when editing the pack"
    Bump `version` (and keep or rotate UUIDs) in `manifest.json` whenever changing textures, glyphs, or UI JSON — otherwise Bedrock clients continue rendering their cached copy.

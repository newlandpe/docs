# SVG Badges Reference

Embed live status badges from `GET /api/badge?id=srv_pub_...`.

## Badge Types (`type`)

| `type` | Output | Color Coding |
| --- | --- | --- |
| `status` (default) | `online` / `offline` | `online` green, `offline` red |
| `players` | `X/max` | Blue |
| `tps` | 1 decimal | `≥19.0` brightgreen, `≥15.0` yellow, `≥10.0` orange, `<10.0` red |
| `software` | Server software or `"unknown"` | Default |
| `version` | Version string | Default |

## Customization Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `id` | (required) | Public ID (`srv_pub_XXXXXXXXXXXX`) |
| `style` | `flat` | `flat`, `flat-square`, `plastic`, `for-the-badge`, `social` |
| `logo` | — | Icon slug from [simpleicons.org](https://simpleicons.org) |
| `logoColor` | — | Hex (URL-encoded `#` as `%23`), RGB/HSL, or CSS color name |
| `logoSize` | standard | `auto` for wider logos |
| `label` | type default | URL-encoded left-side text (e.g. `My%20Server`) |
| `labelColor` | default | Left-side background color |
| `color` | type default | Right-side background color override |
| `cacheSeconds` | `60` | `0`–`86400` seconds (`Cache-Control`) |
| `link` / `links` | — | URL-encoded click target |

## Markdown Example

```markdown
[![Status](https://your-domain.com/api/badge?id=srv_pub_a1b2c3d4e5f6&type=status)](https://play.example.com)
![Players](https://your-domain.com/api/badge?id=srv_pub_a1b2c3d4e5f6&type=players&style=flat-square)
![TPS](https://your-domain.com/api/badge?id=srv_pub_a1b2c3d4e5f6&type=tps&logo=speedtest&logoColor=white)
```

!!! tip "GitHub README caching (Camo)"
    GitHub proxies README images through Camo, which caches responses regardless of `cacheSeconds=0`. Expect a short delay before status changes appear on GitHub pages.

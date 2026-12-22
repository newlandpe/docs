# PrometheusExporter

Exposes live PocketMine-MP telemetry over an embedded HTTP `/metrics` endpoint in Prometheus text format, persisting cumulative join/quit counters across restarts.

- **Repository:** [newlandpe/PrometheusExporter](https://github.com/newlandpe/PrometheusExporter)
- **Requirements:** PocketMine-MP API `5.19.0+` (`load: POSTWORLD`), no external PHP extensions

!!! warning "Security: unauthenticated `/metrics` endpoint"
    The default `exporter.address: 0.0.0.0` exposes `/metrics` publicly without authentication. For production servers, bind `127.0.0.1` (if Prometheus runs on the same host) or restrict port `9100` to your Prometheus server via firewall / VPN / reverse proxy.

## Installation

- **PHAR release:** Place `PrometheusExporter.phar` in `plugins/`.
- **Source folder:** Copy into `plugins/PrometheusExporter/` (requires DevTools / folder plugin loader).

Console prints `[PrometheusExporter] Prometheus endpoint on http://0.0.0.0:9100/metrics` when ready.

## Configuration

`plugin_data/PrometheusExporter/config.yml`:

```yaml
exporter:
  address: 127.0.0.1 # Prefer loopback or private VPN IP in production
  port: 9100
  tick_interval: 20  # Refresh cadence in ticks (20 ≈ 1s)
  socket_backlog: 16
metrics:
  include_memory_details: true
```

Counters persist in `plugin_data/PrometheusExporter/metrics.json` (updated on join/quit and clean shutdown). Delete that file to reset counters.

## Exposed Metrics

| Metric | Type | Notes |
| --- | --- | --- |
| `pocketmine_players_online` | gauge | Current online player count |
| `pocketmine_joins_total` | counter | Persisted across restarts |
| `pocketmine_quits_total` | counter | Persisted across restarts |
| `pocketmine_last_join_ping_ms` | gauge | Omitted until first join |
| `pocketmine_tps_current` / `pocketmine_tps_average` | gauge | Current and average TPS |
| `pocketmine_tick_usage_current` / `pocketmine_tick_usage_average` | gauge | Tick load usage |
| `pocketmine_memory_{usage,real,peak}_bytes` | gauge | Controlled by `include_memory_details` |

## Prometheus Scrape Config & PromQL Examples

```yaml
scrape_configs:
  - job_name: "pocketmine"
    scrape_interval: 15s
    static_configs:
      - targets: ["127.0.0.1:9100"]
        labels:
          server: "lobby-1"
```

Useful queries for Grafana / Alertmanager:

- **Join rate (5m):** `rate(pocketmine_joins_total[5m])`
- **Low TPS alert:** `pocketmine_tps_average < 18`
- **Memory headroom (MB):** `pocketmine_memory_real_bytes / 1024 / 1024`

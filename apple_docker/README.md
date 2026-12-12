# apple

Monitored homelab node. Runs a single node-exporter container that exposes host metrics for Prometheus on [mango](../mango_docker/).

| | |
|---|---|
| **IP address** | `10.0.0.241` |
| **Role** | Monitored node |
| **Stack** | node-exporter |

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| node-exporter | `prom/node-exporter:latest` | `9100` | Exposes CPU, memory, disk, and network metrics |

Metrics endpoint: http://10.0.0.241:9100/metrics

## Usage

```bash
cd apple_docker
docker compose up -d        # start
docker compose ps           # status
docker compose logs -f      # follow logs
docker compose down         # stop
```

## How it works

- `/proc`, `/sys`, and `/` are mounted read-only into the container so it can read host (not container) metrics.
- Pseudo-filesystems (`sys`, `proc`, `dev`, `host`, `etc`) are excluded from filesystem metrics.
- The container restarts automatically unless manually stopped.

## Connecting to Prometheus

This node is **not yet scraped**. Add it to the `node` job in `mango_docker/prometheus/prometheus.yml`:

```yaml
- job_name: 'node'
  static_configs:
  - targets: ['node-exporter:9100','10.0.0.206:9100','10.0.0.241:9100']
```

Then on mango:

```bash
docker compose restart prometheus
```

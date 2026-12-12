# pear

Monitored homelab node. Runs a single node-exporter container that reports host metrics to Prometheus on [mango](../mango_docker/).

| | |
|---|---|
| **IP address** | `10.0.0.206` |
| **Role** | Monitored node |
| **Stack** | node-exporter |

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| node-exporter | `prom/node-exporter:latest` | `9100` | Exposes CPU, memory, disk, and network metrics |

Metrics endpoint: http://10.0.0.206:9100/metrics

## Usage

```bash
cd pear_docker
docker compose up -d        # start
docker compose ps           # status
docker compose logs -f      # follow logs
docker compose down         # stop
```

## How it works

- `/proc`, `/sys`, and `/` are mounted read-only into the container so it can read host (not container) metrics.
- Pseudo-filesystems (`sys`, `proc`, `dev`, `host`, `etc`) are excluded from filesystem metrics.
- The container restarts automatically unless manually stopped.
- Prometheus on mango (`10.0.0.88`) scrapes this node every 15s. The target is already configured in `mango_docker/prometheus/prometheus.yml`.

## Troubleshooting

If the target shows `DOWN` in Prometheus, confirm the endpoint is reachable from mango:

```bash
curl http://10.0.0.206:9100/metrics | head
```

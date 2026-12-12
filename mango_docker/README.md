# mango

Primary homelab server. Hosts the media server and the central monitoring stack.

| | |
|---|---|
| **IP address** | `10.0.0.88` |
| **Role** | Media streaming + monitoring hub |
| **Stack** | Jellyfin, Prometheus, Grafana, node-exporter |

## Services

| Service | Image | Port(s) | URL | Purpose |
|---------|-------|---------|-----|---------|
| Jellyfin | `jellyfin/jellyfin` | `8096/tcp`, `7359/udp` | http://10.0.0.88:8096 | Media streaming (`7359/udp` is client auto-discovery) |
| Prometheus | `prom/prometheus` | `9090` | http://10.0.0.88:9090 | Metrics collection and storage |
| Grafana | `grafana/grafana` | `3000` | http://10.0.0.88:3000 | Dashboards |
| node-exporter | `prom/node-exporter:latest` | `9100` | http://10.0.0.88:9100/metrics | Host metrics for mango |

## Files

```
mango_docker/
├── compose.yaml
├── prometheus/
│   └── prometheus.yml      # Mounted at /etc/prometheus
└── grafana/
    └── datasource.yml      # Mounted at /etc/grafana/provisioning/datasources
```

## Usage

```bash
cd mango_docker
docker compose up -d        # start
docker compose ps           # status
docker compose logs -f      # follow logs
docker compose down         # stop (volumes are kept)
```

## Configuration

### Jellyfin

Media is bind-mounted into the container at `/media`:

| Host path | Container path |
|-----------|----------------|
| `/home/gator/seagate/Movies` | `/media` |

Edit the `source` path in `compose.yaml` to match your own storage. After starting, add `/media` as a library in the Jellyfin setup wizard.

Jellyfin's config and cache directories are not mounted, so **settings, users, and library metadata are lost if the container is recreated**. Uncomment the `/config` and `/cache` volume lines in `compose.yaml` to persist them.

### Prometheus

Config: [`prometheus/prometheus.yml`](prometheus/prometheus.yml)

| Setting | Value |
|---------|-------|
| Scrape interval | 15s |
| Scrape timeout | 10s |
| Evaluation interval | 15s |
| Data volume | `prom_data` (named Docker volume) |

Scrape jobs:

| Job | Targets |
|-----|---------|
| `node` | `node-exporter:9100` (mango), `10.0.0.206:9100` (pear) |
| `prometheus` | `localhost:9090` |

To monitor another host, add `'<ip>:9100'` to the `node` job targets and run `docker compose restart prometheus`.

### Grafana

Config: [`grafana/datasource.yml`](grafana/datasource.yml)

- Prometheus is provisioned automatically as the default datasource (`http://prometheus:9090`, proxy access).
- Default login: `admin` / `grafana`. **Change this** in `compose.yaml` (`GF_SECURITY_ADMIN_PASSWORD`) before exposing the server.
- Dashboard data is not persisted (no `/var/lib/grafana` volume), so dashboards you build in the UI disappear if the container is recreated. Export them as JSON or add a volume.
- A good starting point is the community **Node Exporter Full** dashboard (ID `1860`).

## Notes

- `apple` (`10.0.0.241`) runs a node-exporter but is not yet listed in the Prometheus `node` job.

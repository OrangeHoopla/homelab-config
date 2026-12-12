# homelab-config

Docker Compose configuration for a small three-node homelab. One node hosts media streaming and the monitoring stack; the other two run lightweight exporters so that every machine reports metrics to a central Prometheus/Grafana instance.

## Table of Contents

- [Hardware & Network](#hardware--network)
- [Architecture](#architecture)
- [Servers](#servers)
- [Repository Layout](#repository-layout)
- [Getting Started](#getting-started)
- [Service Reference](#service-reference)
- [Monitoring Flow](#monitoring-flow)
- [Security Notes](#security-notes)
- [Troubleshooting](#troubleshooting)

## Hardware & Network

### Physical topology

All three servers connect by wire to a single switch. The switch uplinks to a personal router/modem, which connects to the ISP's modem/router combo over a bridge connection.

```
   Internet
      │
┌─────┴──────────────────────┐
│  ISP modem/router combo    │   Bridge mode: passes traffic through,
│                            │   routing is not done here
└─────┬──────────────────────┘
      │ bridge connection
┌─────┴──────────────────────┐
│  Personal router/modem     │   Handles routing for the LAN
└─────┬──────────────────────┘
      │
┌─────┴──────────────────────┐
│  Switch                    │
└──┬───────────┬──────────┬──┘
   │           │          │
┌──┴────┐  ┌───┴───┐  ┌───┴───┐
│ mango │  │ pear  │  │ apple │
│ .0.88 │  │ .0.206│  │ .0.241│
└───────┘  └───────┘  └───────┘
```

| Layer | Device | Role |
|-------|--------|------|
| Upstream | ISP modem/router combo | Internet uplink, configured as a bridge |
| Gateway | Personal router/modem | Routes the homelab LAN |
| Switching | Switch | Connects the three servers |
| Compute | mango, pear, apple | Docker hosts, see [Servers](#servers) |

### Why bridge mode

Bridging the ISP gateway means the personal router/modem is the only device doing routing for the homelab. This avoids double NAT, and keeps firewall rules, port forwarding, and DHCP in a single place you control.

### Storage

| Host | Storage | Used for |
|------|---------|----------|
| mango | Seagate drive mounted at `/home/gator/seagate` | Jellyfin media library (`Movies`) |

## Architecture

```
                         ┌──────────────────────────────────────────┐
                         │  mango  (10.0.0.88)                      │
                         │                                          │
                         │  Jellyfin :8096   Grafana :3000          │
                         │                      │                   │
                         │               Prometheus :9090           │
                         │                      │                   │
                         │            node-exporter :9100           │
                         └──────────────────────┼───────────────────┘
                                                │ scrapes :9100
                         ┌──────────────────────┴───────────────────┐
                         ▼                                          ▼
         ┌────────────────────────────┐          ┌────────────────────────────┐
         │  pear  (10.0.0.206)        │          │  apple  (10.0.0.241)       │
         │  node-exporter :9100       │          │  node-exporter :9100       │
         └────────────────────────────┘          └────────────────────────────┘
```

## Servers

| Server | Directory | IP Address | Role | Services |
|--------|-----------|------------|------|----------|
| **mango** | [`mango_docker/`](mango_docker/) | `10.0.0.88` | Media server + monitoring hub | Jellyfin, Prometheus, Grafana, node-exporter |
| **pear** | [`pear_docker/`](pear_docker/) | `10.0.0.206` | Monitored node | node-exporter |
| **apple** | [`apple_docker/`](apple_docker/) | `10.0.0.241` | Monitored node | node-exporter |

## Repository Layout

```
homelab-config/
├── README.md
├── mango_docker/
│   ├── README.md
│   ├── compose.yaml
│   ├── prometheus/
│   │   └── prometheus.yml        # Scrape targets and intervals
│   └── grafana/
│       └── datasource.yml        # Auto-provisioned Prometheus datasource
├── pear_docker/
│   ├── README.md
│   └── compose.yaml
└── apple_docker/
    ├── README.md
    └── compose.yaml
```

## Getting Started

### Prerequisites

- Docker Engine with the Compose plugin (`docker compose`) on each server
- Network connectivity between the servers on port `9100` (mango scrapes pear and apple); all three sit on the same switch and LAN
- Static IPs or DHCP reservations on the personal router for each server, since Prometheus targets are hardcoded by IP
- On mango: a media directory to mount into Jellyfin (see [mango README](mango_docker/README.md#configuration))

### Deploy

Clone the repo on each server and start only that server's stack:

```bash
git clone https://github.com/OrangeHoopla/homelab-config.git
cd homelab-config/<server>_docker
docker compose up -d
```

Deploy the exporter-only nodes (pear, apple) first, then mango.

### Verify

```bash
docker compose ps
docker compose logs -f
```

## Service Reference

| Service | Image | Port(s) | Runs on | Purpose |
|---------|-------|---------|---------|---------|
| Jellyfin | `jellyfin/jellyfin` | `8096/tcp`, `7359/udp` | mango | Media streaming |
| Prometheus | `prom/prometheus` | `9090` | mango | Metrics collection and storage |
| Grafana | `grafana/grafana` | `3000` | mango | Dashboards and visualization |
| node-exporter | `prom/node-exporter:latest` | `9100` | mango, pear, apple | Host-level metrics (CPU, memory, disk, network) |

### Access URLs

| Service | URL |
|---------|-----|
| Jellyfin | http://10.0.0.88:8096 |
| Prometheus | http://10.0.0.88:9090 |
| Grafana | http://10.0.0.88:3000 |
| node-exporter (mango) | http://10.0.0.88:9100/metrics |
| node-exporter (pear) | http://10.0.0.206:9100/metrics |
| node-exporter (apple) | http://10.0.0.241:9100/metrics |

## Monitoring Flow

1. Each server runs **node-exporter**, which reads host metrics from `/proc`, `/sys`, and `/` (mounted read-only).
2. **Prometheus** on mango scrapes every target every 15 seconds.
3. **Grafana** on mango uses Prometheus as its default datasource, provisioned automatically from `grafana/datasource.yml`.

Adding a new server to monitoring takes two steps:

1. Copy `pear_docker/` as a template and run `docker compose up -d` on the new host.
2. Add the host to the `node` job targets in [`mango_docker/prometheus/prometheus.yml`](mango_docker/prometheus/prometheus.yml), then restart Prometheus:

   ```bash
   docker compose restart prometheus
   ```

## Security Notes

- **Grafana credentials are hardcoded** in `mango_docker/compose.yaml` (`admin` / `grafana`). Change them, or move them to an `.env` file that is git-ignored.
- All services are exposed on host ports without TLS or authentication (except Grafana and Jellyfin logins). Keep these servers on the LAN behind the personal router, don't port-forward them directly, or place a reverse proxy in front.
- node-exporter mounts the host root filesystem read-only; this is expected, but it does expose host metadata to anything that can reach port `9100`.
- Images use `latest` or untagged versions. Pin tags if you want reproducible deployments.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Target shows `DOWN` in Prometheus | Open `http://<host>:9100/metrics` from mango; check firewall rules and that the container is running |
| Grafana shows no data | Confirm the datasource under **Connections → Data sources** and that Prometheus targets are `UP` |
| Jellyfin library is empty | Verify the media path bind mount exists on mango and is readable by Docker |

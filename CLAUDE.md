# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Mission Control Dashboard** - A cinematic-style monitoring dashboard for homelab rack infrastructure. Provides real-time visibility into VMs, containers, system resources, and network devices with a mission control aesthetic.

For the complete implementation roadmap, see [PROJECT_PLAN.md](PROJECT_PLAN.md).

### Technology Stack

- **Grafana**: Visualization and dashboard UI
- **Prometheus**: Metrics collection and time-series database
- **Exporters**: Data collection from various sources
  - Node Exporter (system metrics: CPU, RAM, disk, network)
  - cAdvisor or Podman exporter (container metrics)
  - SNMP Exporter (network devices: routers, switches, firewalls)
  - Libvirt Exporter (VM metrics)
- **Container Runtime**: Podman with Podman Compose

### Architecture Flow

```
Homelab Devices → Exporters → Prometheus → Grafana Dashboard
     ↓
  (scrape)         (collect)     (query)      (visualize)
```

## Running the Stack

### Start All Services

```bash
podman compose up -d
```

### Stop All Services

```bash
podman compose down
```

### Access Services

- **Grafana UI**: http://localhost:3000 (default: admin/admin)
- **Prometheus UI**: http://localhost:9090

### View Logs

```bash
# All services
podman compose logs -f

# Specific service
podman compose logs -f grafana
podman compose logs -f prometheus
```

### Restart After Configuration Changes

```bash
# Restart specific service
podman compose restart prometheus
podman compose restart grafana

# Reload Prometheus config without restart
podman exec mission-control-prometheus kill -HUP 1
```

## Development Workflow

### Adding a New Data Source/Exporter

1. Add exporter service to `compose.yaml`
2. Add scrape config to `prometheus/prometheus.yml` under `scrape_configs:`
3. Restart Prometheus: `podman compose restart prometheus`
4. Verify target in Prometheus UI: http://localhost:9090/targets

### Creating/Editing Grafana Dashboards

**Option 1: Provisioned Dashboards (Recommended)**
- Create/export dashboard JSON in `grafana/dashboards/`
- Dashboards auto-load on Grafana startup
- Version controlled and reproducible

**Option 2: Manual Creation**
- Create in Grafana UI
- Export JSON: Dashboard Settings → JSON Model
- Save to `grafana/dashboards/` for version control

### Modifying Prometheus Configuration

1. Edit `prometheus/prometheus.yml`
2. Validate config: `podman exec mission-control-prometheus promtool check config /etc/prometheus/prometheus.yml`
3. Reload: `podman exec mission-control-prometheus kill -HUP 1`

### Adding Alert Rules

1. Create alert file in `prometheus/alerts/` (e.g., `homelab.rules.yml`)
2. Reference in `prometheus/prometheus.yml` under `rule_files:`
3. Reload Prometheus configuration

## Project Structure

```
mission-control/
├── compose.yaml              # Podman Compose stack definition
├── prometheus/
│   ├── prometheus.yml        # Main Prometheus config
│   └── alerts/               # Alert rule files
│       └── *.rules.yml
├── grafana/
│   └── provisioning/
│       ├── datasources/      # Auto-configured data sources
│       │   └── prometheus.yml
│       └── dashboards/       # Dashboard provider config
│           └── default.yml
├── dashboards/               # Dashboard JSON files (provisioned)
│   └── *.json
└── exporters/               # Exporter-specific configs
    └── snmp/                # SNMP exporter config
        └── snmp.yml
```

## Key Configuration Patterns

### Container Runtime

- **Use Podman**: All container commands use `podman` and `podman compose`
- **OCI Standards**: Use `Containerfile` (not Dockerfile) and `compose.yaml` (not docker-compose.yml)
- **Rootless Mode**: Services run rootless unless privileged access required (e.g., node-exporter)

### Prometheus Scrape Configuration

```yaml
scrape_configs:
  - job_name: 'service-name'
    static_configs:
      - targets: ['hostname:port']
    scrape_interval: 15s
```

### Grafana Datasource Provisioning

Located in `grafana/provisioning/datasources/prometheus.yml`:
- Automatically configures Prometheus datasource on startup
- Points to `http://prometheus:9090` (container network)

### Dashboard Provisioning

Located in `grafana/provisioning/dashboards/default.yml`:
- Configures dashboard provider pointing to `/var/lib/grafana/dashboards`
- Dashboards in `dashboards/` directory auto-load

## Common Data Sources

### System Metrics (Node Exporter)

- Metrics: CPU, RAM, disk I/O, network traffic, filesystem usage
- Default port: 9100
- Key metrics: `node_cpu_seconds_total`, `node_memory_*`, `node_disk_*`, `node_network_*`

### Container Metrics (cAdvisor or Podman)

- Metrics: Container CPU, memory, network, filesystem
- cAdvisor port: 8080
- Key metrics: `container_cpu_usage_seconds_total`, `container_memory_usage_bytes`

### Network Devices (SNMP Exporter)

- Requires `exporters/snmp/snmp.yml` generator config
- Default port: 9116
- Query format: `http://snmp-exporter:9116/snmp?target=192.168.1.1&module=if_mib`

### Virtual Machines (Libvirt Exporter)

- Metrics: VM CPU, memory, disk, network per guest
- Default port: 9177
- Requires access to libvirt socket

## Network Architecture

All services communicate on a Podman network (defined in `compose.yaml`):
- Prometheus scrapes exporters by container name
- Grafana queries Prometheus by container name (`http://prometheus:9090`)
- Host ports exposed only for UI access (Grafana:3000, Prometheus:9090)

## Data Persistence

Podman volumes for persistent data:
- `prometheus-data`: Time-series metrics data
- `grafana-data`: Grafana database (dashboards, users, settings)

## Troubleshooting

### Prometheus Target Down

```bash
# Check Prometheus logs
podman compose logs prometheus

# Verify target accessibility from Prometheus container
podman exec mission-control-prometheus wget -O- http://target:port/metrics
```

### Grafana Dashboard Not Loading

```bash
# Check provisioning logs
podman compose logs grafana | grep -i provision

# Verify dashboard JSON syntax
cat dashboards/dashboard-name.json | jq .
```

### Missing Metrics

```bash
# Query Prometheus to verify metric exists
# Visit http://localhost:9090/graph and search for metric name

# Check exporter is returning metrics
curl http://localhost:PORT/metrics
```

## Implementation Status

### Completed: Phase 1 - Base Infrastructure (2026-02-28)

The following components are currently configured and running:

**Services:**
- Prometheus at http://localhost:9090 (scraping itself)
- Grafana at http://localhost:3000 (admin/admin)

**Configuration:**
- Prometheus datasource auto-provisioned in Grafana
- Dashboard provisioning configured (pointing to `dashboards/` directory)
- Directory structure in place for future exporters and dashboards

**Next Phase:**
Phase 2 will add Node Exporter for physical server monitoring. See [PROJECT_PLAN.md](PROJECT_PLAN.md) for details.

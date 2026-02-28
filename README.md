# Mission Control Dashboard

A cinematic-style monitoring dashboard for homelab rack infrastructure with rotating displays for home services, work/lab infrastructure, and network devices.

## Quick Start

### Prerequisites

- Podman and podman compose installed
- Git

### Initial Setup

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd mission-control
   ```

2. Start the stack:
   ```bash
   podman compose up -d
   ```

3. Access the services:
   - **Grafana**: http://localhost:3000 (default credentials: admin/admin)
   - **Prometheus**: http://localhost:9090

## Project Structure

```
mission-control/
├── compose.yaml              # Podman Compose stack definition
├── prometheus/
│   ├── prometheus.yml        # Prometheus configuration
│   └── alerts/               # Alert rule files
├── grafana/
│   └── provisioning/
│       ├── datasources/      # Auto-configured data sources
│       └── dashboards/       # Dashboard provider config
├── dashboards/               # Dashboard JSON files
├── exporters/                # Exporter configurations
│   └── snmp/
└── docs/                     # Additional documentation
```

## Implementation Status

See [PROJECT_PLAN.md](PROJECT_PLAN.md) for the complete implementation roadmap.

- [x] Phase 1: Repository & Base Infrastructure Setup
- [ ] Phase 2: Physical Server Monitoring
- [ ] Phase 3: Libvirt VM Monitoring
- [ ] Phase 4: Container Monitoring
- [ ] Phase 5: Ubiquiti Network Monitoring
- [ ] Phase 6: Home Infrastructure Dashboard
- [ ] Phase 7: Work/Lab Infrastructure Dashboard
- [ ] Phase 8: Network Infrastructure Dashboard
- [ ] Phase 9: Dashboard Rotation & Kiosk Mode
- [ ] Phase 10: Visual Theming & Polish
- [ ] Phase 11: Alerting & Notification (Optional)

### Current Status

**Phase 1 Complete** (2026-02-28)
- ✅ Git repository initialized with proper .gitignore
- ✅ Directory structure created with .gitkeep files
- ✅ Base Podman Compose stack configured
- ✅ Prometheus running and healthy at http://localhost:9090
- ✅ Grafana running and healthy at http://localhost:3000
- ✅ Prometheus datasource auto-provisioned in Grafana
- ✅ Ready for Phase 2: Physical Server Monitoring

## Documentation

- [CLAUDE.md](CLAUDE.md) - Guidance for working with this project
- [PROJECT_PLAN.md](PROJECT_PLAN.md) - Complete implementation roadmap

## License

Private homelab project

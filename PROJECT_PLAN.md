# Mission Control Dashboard - Project Implementation Plan

## Overview

Building a cinematic mission control dashboard for homelab monitoring with:
- **Infrastructure**: Libvirt VMs, Podman/Docker containers, physical servers
- **Home Services**: Home Assistant, game servers, TrueNAS, budgeting software
- **Work/Lab**: RHEL VMs, Red Hat Satellite, Ansible Automation Platform, planned Single-Node OpenShift
- **Network**: Unifi Dream Machine, Unifi 24-port Switch, Unifi Access Points
- **Display**: Three dashboards rotating every 30 seconds in kiosk mode
- **Visual Style**: Dark theme, topology map, alert indicators, real-time graphs, weather map
- **Configuration**: Git-based, easily repeatable setup

## Dashboard Structure

**Display Mode**: Three dashboards in 30-second rotation (Grafana playlist/kiosk mode)

### Dashboard 1: Home Infrastructure
**Purpose**: Monitor personal homelab services and storage

**Components:**
- Home Assistant status and metrics
- Game servers (status, player count, resource usage)
- TrueNAS storage metrics (capacity, I/O, pool health)
- Budgeting software and other home services
- Physical server metrics for home infrastructure hosts
- Container status for home services
- Alert indicators for home infrastructure

**Layout:**
- Top: Overall home infrastructure status bar
- Left: Service status panels (Home Assistant, game servers, etc.)
- Center: TrueNAS storage graphs and capacity
- Right: Host resource usage (CPU, RAM, network)
- Bottom: Recent alerts and events

### Dashboard 2: Work/Lab Infrastructure
**Purpose**: Monitor enterprise learning and experimentation environment

**Components:**
- RHEL VM status and metrics
- Red Hat Satellite server monitoring
- Ansible Automation Platform (controller, execution nodes)
- Planned Single-Node OpenShift cluster monitoring
- Libvirt host metrics for work environment
- VM resource allocation and usage
- Alert indicators for work infrastructure

**Layout:**
- Top: Overall work infrastructure status bar
- Left: Platform status panels (Satellite, AAP, OpenShift)
- Center: VM metrics and resource graphs
- Right: Host metrics for virtualization servers
- Bottom: Recent alerts and automation job status

### Dashboard 3: Network Infrastructure
**Purpose**: Monitor all network devices and connectivity

**Components:**
- Unifi Dream Machine (WAN/LAN throughput, firewall stats)
- Unifi 24-port Switch (port status, bandwidth per port, PoE usage)
- Unifi Access Points (client counts, signal strength, channel utilization)
- Network topology map showing device layout
- Internet connectivity status
- Weather map for visual variety and datacenter context
- Alert indicators for network issues

**Layout:**
- Top: Overall network health status bar
- Left: Unifi device status panels
- Center: Network topology map with overlays
- Right: Bandwidth graphs and client statistics
- Bottom-right: Weather map panel

## Implementation Phases

### Phase 1: Repository & Base Infrastructure Setup

**Tasks:**
1. Initialize git repository
   - Create `.gitignore` (exclude sensitive data, volumes)
   - Initial commit with CLAUDE.md

2. Create directory structure
   ```
   mission-control/
   ├── compose.yaml
   ├── prometheus/
   │   ├── prometheus.yml
   │   └── alerts/
   ├── grafana/
   │   └── provisioning/
   │       ├── datasources/
   │       └── dashboards/
   ├── dashboards/
   ├── exporters/
   │   └── snmp/
   └── docs/
   ```

3. Create base `compose.yaml`
   - Prometheus service
   - Grafana service
   - Podman network configuration
   - Volume definitions

4. Create Prometheus base config
   - `prometheus/prometheus.yml` with basic settings
   - Global scrape interval
   - Alert rule file references

5. Create Grafana provisioning configs
   - Datasource: `grafana/provisioning/datasources/prometheus.yml`
   - Dashboard provider: `grafana/provisioning/dashboards/default.yml`

**Verification:**
- `podman-compose up -d` starts Prometheus and Grafana
- Grafana accessible at localhost:3000
- Prometheus accessible at localhost:9090
- Prometheus datasource auto-configured in Grafana

### Phase 2: Physical Server Monitoring

**Tasks:**
1. Add Node Exporter service to `compose.yaml`
   - Configure for host metrics access
   - Network mode or volume mounts for system access

2. Add Node Exporter scrape config to Prometheus
   - Target: node-exporter:9100
   - Job name: 'node-exporter'

3. Create physical servers dashboard
   - CPU usage gauge/graph per server
   - Memory usage gauge/graph
   - Disk I/O and capacity
   - Network throughput
   - System uptime

4. Configure alert rules for servers
   - High CPU usage (>80% for 5min)
   - High memory usage (>90%)
   - Low disk space (<10%)
   - Server down

**Verification:**
- Node Exporter metrics visible in Prometheus
- Server dashboard displays current metrics
- Test alerts fire correctly

### Phase 3: Libvirt VM Monitoring

**Tasks:**
1. Add Libvirt Exporter to `compose.yaml`
   - Mount libvirt socket
   - Configure for VM metrics collection

2. Add Libvirt scrape config to Prometheus
   - Target: libvirt-exporter:9177
   - Job name: 'libvirt'

3. Create VM monitoring dashboard
   - VM list with status (running/stopped)
   - Per-VM CPU usage
   - Per-VM memory usage
   - VM disk and network I/O
   - VM count summary

4. Configure VM alert rules
   - VM unexpectedly down
   - VM high resource usage

**Verification:**
- Libvirt metrics visible in Prometheus
- VM dashboard shows all VMs and their metrics
- Alerts configured

### Phase 4: Container Monitoring

**Tasks:**
1. Add cAdvisor or Podman exporter to `compose.yaml`
   - Mount container runtime socket
   - Configure for container metrics

2. Add container scrape config to Prometheus
   - Target: cadvisor:8080 or podman-exporter:9092
   - Job name: 'containers'

3. Create container dashboard
   - Running container count
   - Per-container CPU usage
   - Per-container memory usage
   - Container network and disk I/O
   - Container restart counts

4. Configure container alert rules
   - Container restart loops
   - Container high memory usage
   - Container down unexpectedly

**Verification:**
- Container metrics visible in Prometheus
- Dashboard shows all running containers
- Alerts fire on container issues

### Phase 5: Ubiquiti Network Monitoring

**Tasks:**
1. Generate SNMP exporter configuration
   - Create `exporters/snmp/snmp.yml`
   - Configure for Ubiquiti MIBs (interfaces, wireless, etc.)

2. Add SNMP Exporter to `compose.yaml`
   - Mount SNMP config
   - Configure service

3. Add SNMP scrape configs for each Ubiquiti device
   - Router target
   - Switch target(s)
   - Access point target(s)

4. Create Ubiquiti network dashboard
   - Router WAN/LAN throughput
   - Switch port status table
   - Switch port bandwidth graphs
   - AP client counts
   - AP signal strength
   - Device uptime and status

5. Configure network alert rules
   - Device unreachable
   - High error rates on interfaces
   - WAN link down

**Verification:**
- SNMP metrics visible for all Ubiquiti devices
- Network dashboard shows real-time data
- Test port down/up detection

### Phase 6: Home Infrastructure Dashboard

**Tasks:**
1. Identify and tag home infrastructure components
   - Label containers for home services in Prometheus
   - Tag physical servers/VMs by category (home vs work)

2. Create Home Infrastructure dashboard
   - Service status panels (Home Assistant, game servers, budgeting)
   - TrueNAS storage metrics panels
   - Host resource usage graphs
   - Container status for home services
   - Alert panel for home infrastructure

3. Configure service-specific metrics
   - Home Assistant exporter (if available)
   - Game server status (query ports or process monitoring)
   - TrueNAS metrics via SNMP or API

**Verification:**
- All home services visible and reporting
- TrueNAS storage graphs display correctly
- Dashboard provides clear overview of home infrastructure

### Phase 7: Work/Lab Infrastructure Dashboard

**Tasks:**
1. Identify and tag work infrastructure components
   - Label VMs for RHEL, Satellite, AAP by category
   - Tag physical servers/VMs for work environment

2. Create Work/Lab Infrastructure dashboard
   - Platform status panels (Satellite, AAP status)
   - VM metrics and resource graphs
   - Libvirt host metrics
   - Placeholder for planned OpenShift monitoring
   - Alert panel for work infrastructure

3. Configure enterprise platform metrics
   - Red Hat Satellite metrics (systems registered, content sync, etc.)
   - AAP metrics (job status, inventory, execution nodes)
   - Plan for OpenShift Prometheus federation (future)

**Verification:**
- All work VMs and platforms visible
- Platform-specific metrics displaying
- Dashboard provides clear work infrastructure overview

### Phase 8: Network Infrastructure Dashboard

**Tasks:**
1. Create Network Infrastructure dashboard
   - Unifi device status panels
   - Network topology map (Unifi layout)
   - Bandwidth and throughput graphs
   - Client statistics
   - Weather map panel

2. Create or integrate network topology visualization
   - Static diagram of network layout
   - Or use Grafana diagram plugin
   - Device status overlays on topology

3. Add weather data integration
   - OpenWeatherMap API or Weather.gov
   - Weather panel with current conditions
   - Temperature and forecast graphs

**Verification:**
- All Unifi devices reporting correctly
- Topology map displays with status
- Weather data displays and updates

### Phase 9: Dashboard Rotation & Kiosk Mode

**Tasks:**
1. Create Grafana playlist
   - Add all three dashboards to playlist
   - Set 30-second interval per dashboard
   - Configure for continuous loop

2. Configure Grafana for kiosk display
   - Set up kiosk mode URL parameters
   - Create dedicated viewer user (read-only)
   - Configure auto-login or public access (if appropriate)

3. Document kiosk setup
   - Browser configuration for full-screen
   - Auto-start on boot instructions
   - URL with playlist and kiosk parameters

**Verification:**
- Playlist rotates through all 3 dashboards
- 30-second timing is correct
- Kiosk mode displays full-screen without UI chrome

### Phase 10: Visual Theming & Polish

**Tasks:**
1. Configure Grafana dark theme
   - Set theme in grafana.ini or provisioning
   - Test all three main dashboards for readability

2. Apply mission control aesthetic to all dashboards
   - Adjust panel colors (darker backgrounds)
   - Use monospace fonts where appropriate
   - Consistent color scheme across all three dashboards
   - Large, readable fonts for kiosk viewing

3. Optimize panel refresh rates
   - Real-time panels: 5-10s refresh
   - Slower metrics: 30s-1m refresh
   - Balance UX with load
   - Consider 30s dashboard rotation timing

4. Add dashboard descriptions and documentation
   - Panel titles and descriptions
   - Variable filters for home vs work infrastructure
   - Clear visual hierarchy for kiosk display

**Verification:**
- All three dashboards have consistent dark theme
- Readable from distance (kiosk display)
- Performance is acceptable during rotation
- Mission control aesthetic achieved

### Phase 11: Alerting & Notification (Optional)

**Tasks:**
1. Configure Alertmanager (if desired)
   - Add to `compose.yaml`
   - Configure notification channels (email, Slack, etc.)

2. Route alerts to Alertmanager
   - Update Prometheus config
   - Define alert routing rules

**Verification:**
- Test alerts are delivered
- No false positives

## Configuration Repeatability Strategy

### Git Repository Structure
- All configs in version control
- Use `.env` file for secrets (gitignored)
- Document all manual steps in README.md

### Initial Setup Process
1. Clone repository
2. Copy `.env.example` to `.env` and configure
3. Run `podman-compose up -d`
4. Access Grafana, dashboards auto-load

### Backup & Restore
- Export Grafana dashboards to JSON regularly
- Commit to `dashboards/` directory
- Prometheus data backed up via volume snapshots

### Multi-Environment Support
- Use compose overrides for dev/prod differences
- Document environment-specific configs

## Success Criteria

- [ ] All infrastructure components monitored:
  - [ ] Home services (Home Assistant, game servers, TrueNAS, budgeting software)
  - [ ] Work/lab platforms (RHEL VMs, Satellite, AAP, OpenShift ready)
  - [ ] Network devices (Unifi Dream Machine, Switch, APs)
  - [ ] Physical servers and containers
- [ ] Three dashboards created:
  - [ ] Dashboard 1: Home Infrastructure
  - [ ] Dashboard 2: Work/Lab Infrastructure
  - [ ] Dashboard 3: Network Infrastructure
- [ ] Dashboard rotation configured (30-second intervals in kiosk mode)
- [ ] Dashboards auto-provision from git repository
- [ ] Dark theme mission control aesthetic applied consistently
- [ ] Network topology map showing Unifi device layout
- [ ] Weather map integrated into Network dashboard
- [ ] Alerts configured for critical issues
- [ ] Complete setup from git clone to running kiosk display in <10 minutes
- [ ] Documentation allows recreating setup on new hardware

## Next Steps

1. Start with Phase 1 (base infrastructure)
2. Progress through phases sequentially
3. Test each phase before moving to next
4. Commit working configs at each phase milestone

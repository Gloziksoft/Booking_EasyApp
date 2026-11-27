# Production VM Maintenance – 2026-11-27

## Overview
Performed Ubuntu updates, safe cleanup, Docker inspection and VM restart.

## Maintenance
- Updated Ubuntu packages.
- Reduced system journal logs using `journalctl --vacuum-time=30d`.
- Removed unused monitoring images from the Booking VM:
  - Grafana 10.4.2
  - Prometheus v2.51.2
  - cAdvisor v0.55.1
- Preserved application images, database volumes and rollback images.
- Verified Docker service and container restart policies.
- Rebooted the VM and verified automatic container startup.

## Monitoring
- Prometheus and Grafana run centrally on Toolnest.
- Booking cAdvisor remains active for container metrics.
- Prometheus Node Exporter remains active on port 9100.
- Toolnest Prometheus configuration scrapes Booking system metrics at `10.0.0.54:9100`.

## Post-reboot verification
- Docker: active
- Containers: 4/4 running
- cAdvisor: healthy
- Disk usage: 34% (30 GB available)

## Result
Booking VM successfully updated, cleaned and rebooted.
Application, PostgreSQL, pgAdmin and monitoring exporters are running.

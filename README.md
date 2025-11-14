# Prometheus Monitoring Setup

A Prometheus-based monitoring solution for infrastructure and Docker environments with Slack alerting.

## Files Overview

### `prometheus.yml`
Main Prometheus configuration file that defines:
- **Scrape interval**: 15s
- **Alertmanager endpoint**: 192.168.56.210:9093
- **Monitored targets**:
  - Node exporters (Ansible, Production, Deployment, Jenkins, Nexus_Sonar, Harbor VMs)
  - Docker engines (Harbor, Deployment, Production)
  - cAdvisor instances for container monitoring

All node exporter jobs use HTTPS with basic authentication.

### `rules.yml`
Alert rules configuration containing:
- **Down alerts**: Triggers when services/nodes go down (2m duration for nodes, instant for Docker/cAdvisor)
- **Recovery alerts**: Fires when services come back up after being down
- **Monitored services**: Nexus, Sonar, Prometheus, Ansible, Production, Deployment, Jenkins, Harbor nodes, Docker engines, and cAdvisor instances

### `alertmanager.yml`
Alert routing and notification configuration:
- **Routing**: Groups alerts by team and environment
- **Receivers**: 
  - Slack notifications to `#java_application_tm` channel
  - Webhook endpoint (http://127.0.0.1:5001/)
- **Inhibit rules**: Suppresses warning alerts when critical alerts are active

## Quick Start

1. Ensure all target VMs are accessible
2. Place SSL certificate at `/etc/prometheus/node_exporter.crt`
3. Update Slack webhook URL in `alertmanager.yml`
4. Start Prometheus and Alertmanager services

## Network Details
- Alertmanager: 192.168.56.210:9093
- Monitored subnet: 192.168.56.x

# Azure Observability & OpenCost FinOps Stack

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-KQL-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![FinOps](https://img.shields.io/badge/OpenCost-FinOps-2E7D32?style=for-the-badge)

Unified **Observability & Cloud Cost Optimization** toolkit featuring containerized **Prometheus + Grafana**, **OpenCost** exporter configuration, and **Azure Monitor KQL / Resource Graph** queries.

## Quick Start

```bash
docker compose up -d
# Grafana:    http://localhost:3000
# Prometheus: http://localhost:9090
```

## Included KQL Queries
- `kql/unattached-disks.kql` — Detect orphaned managed disks for FinOps cleanup
- `kql/log-ingestion-cost.kql` — Top billable Log Analytics tables driving spend
- `kql/firewall-denied.kql` — Azure Firewall denied traffic rules

> Maintained by **Vijay Kumar** — DevSecOps Engineer & Azure Cloud Architect | [LinkedIn](https://www.linkedin.com/in/vijay-kumar-hwl)
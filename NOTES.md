# Observability & OpenCost FinOps — Notes

## 1. Monitoring Pillars (Azure + OSS)
- **Metrics** (Prometheus / Azure Monitor Metrics): CPU, memory, latency, error rate
- **Logs** (Log Analytics / KQL): Diagnostics, Firewall denies, audit logs, ingestion volume
- **Visualization & Alerting** (Grafana / Datadog / Azure Alerts): SLO dashboards & actionable paging

## 2. Top FinOps Cost Levers
1. **Unattached Managed Disks** — snapshot if needed, delete orphans
2. **Oversized VMs** — right-size using 30-day CPU/Mem/IOPS percentiles
3. **Log Analytics Ingestion** — drop noisy tables, filter debug logs, archive cold data
4. **Dev/UAT Auto-Shutdown & Start** — stop paying for non-prod 24/7
5. **Reserved Capacity / Savings Plans** — commit steady-state Prod workloads
6. **OpenCost** — allocate spend per namespace/team/workload

## 3. KQL Operator Quick Reference
- `where` — filter rows early (huge performance boost!)
- `summarize` — aggregate (`count()`, `sum()`, `avg()`, `percentile()`)
- `project` — select specific columns
- `order by ... desc | take N` — surface top offenders fast
- `ago(30d)` — relative time filter

## 4. Alerting Best Practice
Alert on **symptoms** (SLO burn rate, latency spike, failed backups, Firewall deny surges), not noisy transient CPU spikes.
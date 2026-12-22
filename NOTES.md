# Observability & OpenCost FinOps — Basic to Advanced Complete Notes

> Master guide covering **Metrics, Logs, Traces**, **Prometheus + Grafana**, **Datadog / Azure Monitor**, **KQL from basic to advanced**, and **OpenCost FinOps optimization**.

---

## 🟢 Level 1: BASIC (The 3 Pillars of Observability)

| Pillar | What It Is | Example Tools | Question Answered |
| :--- | :--- | :--- | :--- |
| **Metrics** | Numeric time-series measurements | Prometheus, Azure Monitor Metrics, Datadog | *Is CPU / error rate / latency spiking?* |
| **Logs** | Timestamped discrete event records | Log Analytics (KQL), Loki, Elasticsearch | *What exact error happened & why?* |
| **Traces** | Request path across microservices | OpenTelemetry, App Insights, Datadog APM | *Which service is slowing down this request?* |

### Prometheus Pull Model vs Push Model
- **Prometheus** uses a **pull (scrape)** model — every `scrape_interval` (e.g., `15s`), it fetches HTTP `/metrics` from targets defined in `prometheus.yml`.
- **Grafana** sits on top, querying Prometheus / Azure Monitor / Log Analytics to visualize dashboards and send alerts.

---

## 🟡 Level 2: INTERMEDIATE (KQL Essentials & FinOps Levers)

### 2.1 KQL Pipeline Syntax (Read Top → Bottom)
```kusto
TableName
| where TimeGenerated > ago(24h)          // 1. Always filter time FIRST (speed + cost)
| where Action == "Deny"                  // 2. Filter rows
| summarize Count = count() by SourceIp   // 3. Aggregate
| order by Count desc                     // 4. Sort
| take 10                                 // 5. Limit output
```

### 2.2 The 7 Real-World Azure FinOps Levers
1. **Unattached Managed Disks** → orphaned after VM deletion; snapshot if needed, delete.
2. **Idle Public IPs / NICs / LBs** → remove abandoned network assets.
3. **Oversized VMs / Compute** → rightsize using 30-day p95 CPU, Memory & IOPS.
4. **Log Analytics Ingestion Cost** → identify chatty tables (`Usage` table!), filter verbose logs, move cold data to **Basic Logs** or **Archive** tier.
5. **Dev / UAT Auto-Shutdown & Auto-Start** → saves ~65% compute cost outside business hours!
6. **Reserved Capacity / Savings Plans** → 1-year or 3-year commitments for predictable Prod workloads.
7. **OpenCost / Kubernetes Allocation** → break down spend by namespace, team, app label, and idle requests vs actual usage.

---

## 🔴 Level 3: ADVANCED (Production Alerting, KQL Joins & SLOs)

### 3.1 Advanced KQL Queries

**A) Detect Sudden Log Ingestion Anomaly (>2× Yesterday):**
```kusto
Usage
| where IsBillable == true and TimeGenerated > ago(7d)
| summarize DailyGB = round(sum(Quantity)/1024, 2) by bin(TimeGenerated, 1d), DataType
| order by TimeGenerated desc, DailyGB desc
```

**B) Compute p95 Latency & Error Rate (SLI Calculation):**
```kusto
AppRequests
| where TimeGenerated > ago(1h)
| summarize
    TotalReq = count(),
    FailedReq = countif(Success == false),
    P50_ms = percentile(DurationMs, 50),
    P95_ms = percentile(DurationMs, 95),
    P99_ms = percentile(DurationMs, 99)
  by Name
| extend ErrorRatePct = round(100.0 * FailedReq / TotalReq, 2)
| order by ErrorRatePct desc
```

**C) Find VMs Without Active Backups (Join / Leftanti in Resource Graph):**
```kusto
Resources
| where type == "microsoft.compute/virtualmachines"
| project vmId = tolower(id), vmName = name, resourceGroup, subscriptionId
| join kind=leftanti (
    RecoveryServicesResources
    | where type == "microsoft.recoveryservices/vaults/backupfabrics/protectioncontainers/protecteditems"
    | extend vmId = tolower(tostring(properties.sourceResourceId))
    | project vmId
) on vmId
```

### 3.2 Golden Signals & Alert Hygiene
Monitor the **4 Golden Signals**: **Latency, Traffic, Errors, Saturation**.
- Alert on **user-impacting symptoms** (5xx surge, failed backups, Firewall deny spikes, p95 latency breach) instead of noisy CPU > 80% for 1 minute.
- Use **Multi-Window Burn-Rate Alerts** for SLOs: fast burn (page immediately) vs slow burn (create ticket).
- Always attach a **runbook link** inside every firing alert so on-call engineers know exactly what to check first.

### 3.3 PromQL Cheat Sheet (Prometheus / Grafana / OpenCost)
```promql
# CPU utilization % per instance
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# HTTP 5xx error ratio
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# OpenCost: monthly projected cost by namespace
sum(node_total_hourly_cost) by (node) * 730
```
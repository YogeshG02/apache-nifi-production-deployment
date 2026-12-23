# 12 - Monitoring with Prometheus and Grafana

## Monitoring goals

Monitor availability, cluster health, JVM health, repository capacity, flow throughput, back pressure, queue age, bulletin/error rates, certificate expiry and host resources.

## Integration options

Use a supported NiFi metrics/reporting integration or approved exporter compatible with the exact NiFi release. Confirm whether metrics are exposed through a reporting task, API, JMX or exporter. Do not assume a generic `/metrics` endpoint exists by default.

## Prometheus

`configurations/monitoring/prometheus.yml.example` is a scrape configuration template. Replace targets and configure the actual metrics endpoint/exporter and authentication/TLS as required.

## Grafana

Create dashboards for:
- Node availability and cluster membership
- JVM heap/non-heap and garbage collection
- CPU, memory, disk and inode utilization
- FlowFiles/bytes in and out
- Queued FlowFiles and back pressure
- Processor errors and bulletins
- Repository utilization and certificate expiry

Alert thresholds must be based on workload baselines and operational SLOs.

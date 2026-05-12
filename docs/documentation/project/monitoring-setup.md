# GPM-204: Prometheus and Grafana Monitoring Setup

## Local Monitoring (Docker Compose)
prometheus-server: scrapes all 8 services at /actuator/prometheus
grafana-server: displays dashboards from Prometheus data
tracing-server (Zipkin): collects distributed traces

## Production Monitoring (EKS)
kube-prometheus-stack installed via Helm in monitoring namespace
Includes: Prometheus, Grafana, Alertmanager, node-exporter
PodMonitor configured to scrape petclinic namespace

## Key Dashboards
Spring Boot Observability (ID 12740): HTTP, JVM metrics
Kubernetes Overview (ID 315): node and pod metrics
JVM Micrometer (ID 4701): heap, GC, threads

## Metrics Available
http_server_requests_seconds_count: request count
jvm_memory_used_bytes: memory usage
process_cpu_usage: CPU percentage
hikaricp_connections_active: DB connection pool (MySQL services)

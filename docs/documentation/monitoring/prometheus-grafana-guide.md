# Prometheus and Grafana Documentation Guide

**Jira Ticket:** GPM-177  
**Author:** Ally Buruhani (obunha)


---

## Overview

The Spring PetClinic Microservices application ships with a pre-configured monitoring stack consisting of **Prometheus** (metrics collection) and **Grafana** (visualisation). Both run as containers alongside the application services, provisioned automatically via Docker Compose.

---
## Overview
The PetClinic project includes a complete monitoring stack.
Locally via Docker Compose.
In production via kube-prometheus-stack on EKS.

## Prometheus
What: Collects and stores metrics from all 8 services
Local URL: http://localhost:9091
Production: accessed via kubectl port-forward

How to use:
1. Open Prometheus UI
2. Status -> Targets: verify all 8 services show State: UP
3. Graph tab: enter PromQL query and click Execute

Useful queries:
up                                    shows which services are running
rate(http_server_requests_seconds_count[1m])  request rate per service
jvm_memory_used_bytes                 memory usage per service

## Grafana
What: Visualises Prometheus metrics in dashboards
Local URL: http://localhost:3030
Login: admin / admin (local), admin / petclinic123 (production)

Pre-built dashboards:
Spring Boot Observability (ID: 12740): HTTP metrics, JVM stats
Kubernetes Overview (ID: 315): node and pod metrics
JVM Micrometer (ID: 4701): JVM heap, GC, threads

How to import a dashboard:
1. Dashboards -> New -> Import
2. Enter dashboard ID (e.g. 12740)
3. Select Prometheus as data source
4. Click Import

## Zipkin
What: Distributed tracing — shows request paths across services
Local URL: http://localhost:9411

How to use:
1. Open Zipkin UI
2. Find Traces
3. Select service from dropdown
4. Click Run Query
5. Click any trace to see the full service call chain

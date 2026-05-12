# GPM-119: Docker Summary for Documentation Team

## Project: Spring Petclinic Microservices on AWS
## Team: Achievers11-DevOps
## Documentation Lead: Ally Buruhani (Obunha)

---

## 1. Purpose of This Document

This summary gives the Documentation Team a clear, high-level understanding of how Docker is used in the Spring Petclinic Microservices project — from local development through to production deployment on AWS EKS.

---

## 1.1. Why Docker?

The project runs 8 independent microservices. Docker solves three problems:

1. **Consistency** — every developer and every CI runner builds and runs identical environments regardless of their OS.
2. **Isolation** — each service runs in its own container with its own dependencies, eliminating version conflicts.
3. **Portability** — the same image built locally can be pushed to AWS ECR and run on EKS in production without modification.

---

## 2. Quick Reference 
|what | Command |
|Start all service | docker compose up -d |
|stop all services | docker compose down |
|check running | docker compose ps |
|View logs | docker logs {name} --tail=50 |
|Fix conflicts | docker compose down --remove-orphans |


## 3. Services URLS (after docker compose up -d)
| URL | Service |
|-----|---------|
|http://localhost:8080 | Petclinic app (main entry) |
|http://localhost:8761 | Eureka dashboard |
|http://localhost:9090 | Admin server |
|http://localhost:3030 | Grafana (admin/admin) |
|http://localhost:9091 | Prometheus |
|http://localhost:9411 | Zipkin |

## 3.1: Startup Order (automatic via Docker Compose)
1. config-server (must be healthy first)
2. discovery-server (must be healthy second)
3. All other services (start in parallel after step 2)

## 3.2: Known Behaviour (not error)
AZURE_OPENAI_KEY warning: expected, ignore it
Owners page empty: H2 in-memory DB resets - add data manually
Slow startup on WSL2: normal - allow 3-5 minutes


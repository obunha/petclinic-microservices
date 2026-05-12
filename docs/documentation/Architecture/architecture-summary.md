# GPM-70: Architecture Summary For Documentation Team

## Project: Spring Petclinic Microservices on AWS
## Team: Achievers11-DevOps
## Documentation Lead: Ally Buruhani (Obunha)


---

## 1. Overview

Spring PetClinic Microservices is a distributed, cloud-native version of the classic Spring PetClinic sample application. It demonstrates how a monolithic Spring Boot application can be decomposed into independently deployable microservices using Spring Cloud, Spring AI, and Docker.

The system manages a veterinary clinic's core operations: pet owners, pets, veterinarians, and clinic visits — with an added AI-powered chatbot interface.

## 1.1 What we Built
A production-grade deployment of Spring Petclinic Microservice on  AWS EKS. 8 microservices, fully Automated CI/CD, GitOps deployment, and Monitoring
---

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.0.1 |
| Cloud | Spring Cloud 2025.1.0 |
| Service Discovery | Netflix Eureka |
| API Gateway | Spring Cloud Gateway (WebFlux/reactive) |
| Configuration | Spring Cloud Config Server |
| Circuit Breaker | Resilience4j |
| Tracing | OpenTelemetry + Zipkin |
| Metrics | Micrometer + Prometheus + Grafana |
| AI / LLM | Spring AI (OpenAI `gpt-4o-mini` or Azure OpenAI `gpt-4o`) |
| Database (default) | HSQLDB (in-memory); MySQL supported via `mysql` profile |
| Containerisation | Docker / Podman + Docker Compose |
| CI/CD | GitHub Actions (Maven build on push/PR to `main`) |
| Admin | Spring Boot Admin |
| Resilience testing | Spring Boot Chaos Monkey |
| Build tool | Maven (Maven Wrapper `mvnw`) |

---

## 3. Microservices Inventory

| Service | Container Port | Description |
|---|---|---|
| **config-server** | 8888 | Centralised configuration — all other services fetch their config from here on startup. |
| **discovery-server** | 8761 | Eureka service registry — services register here and discover each other by name instead of hard-coded URLs. |
| **api-gateway** | 8080 | Single entry point for all client traffic. Routes requests to backend services via load-balanced (`lb://`) URIs. Hosts the AngularJS frontend. |
| **customers-service** | 8081 | Manages pet owners and their pets (CRUD). Exposes `/api/customer/**`. |
| **visits-service** | 8082 | Manages clinic visit records. Exposes `/api/visit/**`. |
| **vets-service** | 8083 | Manages veterinarian data. Exposes `/api/vet/**`. |
| **genai-service** | 8084 | AI chatbot backed by OpenAI or Azure OpenAI. Exposes `/api/genai/**`. |
| **admin-server** | 9090 | Spring Boot Admin UI — monitors health, metrics, and logs of all registered services. |
| **tracing-server** | 9411 | Zipkin — collects and visualises distributed traces. |
| **prometheus-server** | 9091 | Scrapes `/actuator/prometheus` from each service every 15 s. |
| **grafana-server** | 3030 | Dashboards over Prometheus data (Spring PetClinic Metrics dashboard pre-provisioned). |

---

## 4. Architecture Diagram (Logical View)

```
Browser / Client
      │
      ▼
┌─────────────────┐
│   API Gateway   │  :8080  (Spring Cloud Gateway + AngularJS UI)
│  Circuit Breaker│◄──────────── Resilience4j (fallback / retry)
└────────┬────────┘
         │  routes by path prefix (lb:// → Eureka)
   ┌─────┼──────────────────────┬────────────────────┐
   ▼     ▼                      ▼                    ▼
customers-service  visits-service  vets-service  genai-service
   :8081            :8082           :8083          :8084
   │                                               │
   └───────── HSQLDB / MySQL ────────────────┘    OpenAI / Azure OpenAI
                                                    (external LLM)

Infrastructure / Cross-cutting
┌──────────────────┐  ┌──────────────────┐  ┌─────────────────────┐
│  Config Server   │  │ Discovery Server │  │  Admin Server       │
│     :8888        │  │    :8761 Eureka  │  │     :9090           │
└──────────────────┘  └──────────────────┘  └─────────────────────┘

Observability
┌──────────────────┐  ┌──────────────────┐  ┌─────────────────────┐
│  Zipkin Tracing  │  │   Prometheus     │  │    Grafana          │
│     :9411        │  │     :9091        │  │     :3030           │
└──────────────────┘  └──────────────────┘  └─────────────────────┘
```

---

## 4.1: Architecture Plan Layers
Layer 1 - Source Code: Github (Achievers11-DevOps org)
Layer 2 - CI/Cd: Github Actions builds Docker images -> ECR
Layer 3 - GitOps: ArgoCD deploys from platform repo to EKS
Layer 4 - Platform: AWS EKS (Kubernetes (k8s)) runs all 8 microservice
Layer 5 - Data: RDS Mysql stores owner/pet/visit data
Layer 6 - Secrets: AWS Secret Manager -> External Secret Operator
Layer 7 - Networking: ALB -> api-gateway -> all services
Layer 8 - Monitoring: Prometheus + Grafana + Zipkin

## 4.2: Repo Design
Two repo pattern,
1: Petclinic-microservices: Apllication source code + CI pipeline
2: Petclinic-k8s-platform: Terraform + Helm +  Argocd manifests

## 5. Service Startup Order

The Docker Compose `depends_on` + `healthcheck` pattern enforces this startup sequence:

1. **config-server** — must be healthy before anything else starts.
2. **discovery-server** — depends on config-server being healthy.
3. **Business services** (customers, visits, vets, genai, api-gateway, admin-server) — all depend on both config-server and discovery-server being healthy.
4. **Observability services** (tracing-server, prometheus-server, grafana-server) — start independently (no dependencies declared).

---

## 6. Cross-cutting Concerns

### 6.1 Configuration Management
All service configuration is externalised to **Config Server** (`:8888`). Services resolve it at boot via:
```yaml
spring.config.import: optional:configserver:${CONFIG_SERVER_URL:http://localhost:8888/}
```
The `docker` Spring profile switches the URL to `http://config-server:8888` (container hostname).

### 6.2 Service Discovery
Eureka (`:8761`) is used for dynamic service registration and discovery. The API Gateway uses `lb://service-name` URIs — Spring Cloud LoadBalancer resolves these to live instances at runtime.

### 6.3 Resilience
- **Circuit Breaker**: Resilience4j wraps all gateway routes. A default circuit breaker forwards failed requests to `/fallback`. The GenAI route has its own named circuit breaker (`genaiCircuitBreaker`).
- **Retry**: The gateway retries once on `SERVICE_UNAVAILABLE` for `POST` requests.
- **Chaos Monkey**: Available via the `chaos-monkey` Spring profile for fault-injection testing (latency, exceptions, memory, kill-application assaults).

### 6.4 Observability
- **Distributed Tracing**: OpenTelemetry instruments services; traces are exported to Zipkin (`:9411`).
- **Metrics**: Micrometer exposes JVM, HTTP, and custom business metrics (`petclinic.owner`, `petclinic.pet`, `petclinic.visit`) at `/actuator/prometheus`. Prometheus scrapes them every 15 s. Grafana visualises them on a pre-built dashboard.
- **Logging**: Logback with Spring profile-aware configuration in each service.
- **Admin**: Spring Boot Admin aggregates health, env, metrics, and log levels for all registered services.

### 6.5 AI Chatbot (GenAI Service)
- Built with **Spring AI** (reactive web application).
- Supports **OpenAI** (`gpt-4o-mini`, default) or **Azure OpenAI** (`gpt-4o`) — switchable via the POM dependency and environment variables.
- API keys supplied via environment variables `OPENAI_API_KEY` / `AZURE_OPENAI_KEY` + `AZURE_OPENAI_ENDPOINT`.
- A `demo` key (rate-limited, `gpt-4o-mini` only) is available for development without a paid account.

---

## 7. Database

| Mode | Configuration |
|---|---|
| **Default** | HSQLDB in-memory; auto-populated at startup. No external DB needed. |
| **MySQL** | Start MySQL (`docker run ... mysql:8.4.5`) and activate `--spring.profiles.active=mysql` on customers-service, visits-service, and vets-service. Schema and seed data SQL scripts live under `db/mysql/` in each service. |

---

## 8. API Routing (Gateway)

| Path Prefix | Routed to | Notes |
|---|---|---|
| `/api/vet/**` | vets-service | 2 path segments stripped |
| `/api/visit/**` | visits-service | 2 path segments stripped |
| `/api/customer/**` | customers-service | 2 path segments stripped |
| `/api/genai/**` | genai-service | 2 path segments stripped + own circuit breaker |
| `/` (static) | Embedded AngularJS UI | Served directly from api-gateway |

---

## 9. CI/CD Pipeline

GitHub Actions (`maven-build.yml`) triggers on push and pull requests to `main`:
- Sets up JDK 17 (Adoptium distribution).
- Runs `mvn -B package` — builds all modules and runs unit tests.

Docker images for `linux/amd64` and `linux/arm64` are published to DockerHub under the `springcommunity` organisation.

---

## 10. Key Ports Reference

| Service | Port |
|---|---|
| API Gateway (UI) | 8080 |
| Customers Service | 8081 |
| Visits Service | 8082 |
| Vets Service | 8083 |
| GenAI Service | 8084 |
| Config Server | 8888 |
| Discovery Server (Eureka) | 8761 |
| Admin Server | 9090 |
| Zipkin Tracing | 9411 |
| Prometheus | 9091 |
| Grafana | 3030 |

---

## 11. Repository Structure

```
spring-petclinic-microservices/
├── spring-petclinic-admin-server/       # Spring Boot Admin
├── spring-petclinic-api-gateway/        # Gateway + AngularJS frontend
├── spring-petclinic-config-server/      # Centralised config
├── spring-petclinic-customers-service/  # Owners & Pets domain
├── spring-petclinic-discovery-server/   # Eureka registry
├── spring-petclinic-genai-service/      # AI chatbot
├── spring-petclinic-vets-service/       # Veterinarians domain
├── spring-petclinic-visits-service/     # Clinic visits domain
├── docker/                              # Grafana & Prometheus Dockerfiles + config
├── docs/                                # Screenshots, diagrams, documentation
├── scripts/                             # Chaos testing and image push helpers
├── docker-compose.yml                   # Full-stack local deployment
└── pom.xml                              # Parent Maven POM (multi-module)
```

---

*This document was produced for Jira ticket GPM-70 as part of the project documentation initiative.*

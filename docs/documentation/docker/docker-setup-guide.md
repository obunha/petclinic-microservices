# GPM-116: Docker Setup Guide

## Project: Spring Petclinic Microservices on AWS
## Team: Achievers11-DevOps
## Documentation Lead: Ally Buruhani (Obunha)

---

## Overview

This guide walks you through setting up and running the Spring Petclinic Microservices application using Docker and Docker Compose on your local machine. By the end, all 11 services (8 microservices + Grafana, Prometheus, Zipkin) will be running locally.

---

## 1. Prerequisites

Before starting, ensure the following are installed and running on your machine:

| Requirement | Version | Notes |
|---|---|---|
| Docker Desktop (or Docker Engine) | Latest stable | Must be running before any command |
| Docker Compose | v2+ | Bundled with Docker Desktop |
| Java (JDK) | 17 | Required to build from source |
| Maven Wrapper | Included | `./mvnw` script in repo root |
| Git | Any | To clone the repository |
|WSL Ubuntu| 22.04| For linux Command or (Native Ubuntu)
|8 GB RAM and 20GB SPACE| 



## 2. Install Docker
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo usermod -aG docker $USER
newgrp docker
docker --version

## 2.1 Install Docker Compose v2
sudo apt install -y docker-compose-v2
docker compose version

## 3 Clone and Run Petclinic

```bash
git clone https://github.com/Achievers11-DevOps/spring-petclinic-microservices.git
cd spring-petclinic-microservices
```
sudo service docker start
docker compose up -d
---

## 3.1 Wait For Services to Start
Wait 3-5 minutes on WSL2 Ubuntu
config-server takes ~30 seconds to become healthy
discovery-server takes ~194 seconds to start
All other services start after discovery-server is healthy

## 3.2 VErify Everything is Running
docker compose ps
Expected: 11 containers in Up or Healthy status

## 4. Service Access URLs

Once the stack is running, access services at:

| Service | URL | Notes |
|---|---|---|
| Application UI | http://localhost:8080 | Main AngularJS frontend |
| Eureka Dashboard | http://localhost:8761 | Service registry — check all services are registered |
| Config Server | http://localhost:8888 | Centralised config |
| Admin Server | http://localhost:9090 | Spring Boot Admin |
| Zipkin Tracing | http://localhost:9411/zipkin/ | Distributed traces |
| Prometheus | http://localhost:9091 | Metrics scrape targets |
| Grafana Dashboards | http://localhost:3030 | Pre-built PetClinic Metrics dashboard |
| Spring PetClinic Metrics (Grafana) | http://localhost:3030/d/69JXeR0iw/spring-petclinic-metrics | Direct dashboard link |

---

## 5 Stop the Application
docker compose down

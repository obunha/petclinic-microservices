# GPM-115: Docker Commands Reference

## Project: Spring Petclinic Microservices on AWS
## Team: Achievers11-DevOps
## Documentation Lead: Ally Buruhani (Obunha)

---

## Overview

This reference documents every Docker command used by the Achievers11-DevOps team across local development, CI/CD, image registry management, and observability for the Spring Petclinic Microservices project.

---

## 1. Daily Command

### 1.1 Start Docker
sudo servuce docker start
docker ps

### 1.2 Start Full Application Stack
cd ~/petclinic-microservices
docker compose up -d


### 1.3 Checking Container Running
docker compose ps


### 1.4 Stop Application
docker compose down


### 1.5 Stop and Remove Everything Including Volume
docker compose down -v

---

## 2. Troubleshooting Command

### 2.1 Removing Confilicting containers (when up fails)
docker compose down --remove-orphans
docker container prune -f
docker compose up -d

### 2.2 View Logs for a specific service
docker logs config-server --tail=50
docker logs discovery-server --tail=50
docker compose logs --follow


### 2.3 Check Container resource usage
docker stats --no-stream


### 2.4 Remove unused images and containers
docker system prune -f


## 3. Build Commands

### 3.1 Build All Docker images from sorce
./mvnw clean install -P buildDocker -Dmaven.test.skip=true


### 3.2 List all built images
docker images | grep springcommunity

### 3.3 Tag and Psh image to ECR
aws ecr get-login-password --region us-east-1 | docker login --username 
AWS --password-stdin {ECR_REGISTRY}
docker tag springcommunity/spring-petclinic-api-gateway:latest {ECR_REGISTRY}/api-gateway:latest
docker push {ECR_REGISTRY}/api-gateway:lates


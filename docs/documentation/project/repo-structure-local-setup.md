# GPM-199: Repository Structure and Local Setup Guide

## Repository Structure

### petclinic-microservices (App Repo)
spring-petclinic-config-server/      Config server source
spring-petclinic-discovery-server/   Eureka source
spring-petclinic-api-gateway/        API gateway source
spring-petclinic-customers-service/  Customers source
spring-petclinic-vets-service/       Vets source
spring-petclinic-visits-service/     Visits source
spring-petclinic-admin-server/       Admin source
spring-petclinic-genai-service/      GenAI source
docker-compose.yml                   Local development stack
.github/workflows/ci.yml             GitHub Actions CI/CD
docs/                                All team documentation

### petclinic-k8s-platform (Platform Repo)
terraform/                           AWS infrastructure as code
helm/petclinic/                      Kubernetes deployment charts
argocd/                              GitOps manifests
.github/workflows/infra.yml          Terraform CI/CD
docs/                                Infrastructure documentation

## Local Setup — Quick Start
sudo service docker start
git clone https://github.com/Achievers11-DevOps/petclinic-microservices.git
cd petclinic-microservices
docker compose up -d
# Wait 3-5 minutes
# Open http://localhost:8080

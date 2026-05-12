# GPM-201: Docker and Containerization Process

## How Docker is Used
Each microservice is packaged as a Docker container.
docker-compose.yml runs all 11 containers locally.
In production, images stored in ECR and run on EKS.

## Container Registry: ECR
8 ECR repositories in us-east-1
One repository per service
Images tagged with Git SHA for traceability

## Build Process
./mvnw clean install -P buildDocker -Dmaven.test.skip=true
This builds all 8 Docker images locally
GitHub Actions does this automatically on every push to main

## Container Networking
All containers share one Docker network: petclinic-microservices_default
Services reference each other by container name as hostname
Only api-gateway port 8080 is exposed externally

## Startup Dependencies
docker compose depends_on with healthcheck ensures:
  config-server starts first
  discovery-server starts after config-server is healthy
  All others start after discovery-server is healthy

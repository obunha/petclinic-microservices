# GPM-117: Docker Troubleshooting Guide

## Project: Spring Petclinic Microservices on AWS
## Team: Achievers11-DevOps
## Documentation Lead: Ally Buruhani (Obunha)

---

## Overview

This guide covers the most common Docker and Docker Compose issues encountered when running or building the Spring Petclinic Microservices stack, along with their root causes and fixes.

---

## PRoblem 1. Container name already in use
Error: Container name /prometheus-server already in use
Cause: Previous session containers not cleaned up

Fix:
   docker compose down --remove-orphans
   docker container prune -f
   docker compose up -d



## Problem 2: Config-server or discovery-server shows unhealthy
Error: dependency failed to start: container is unhealthy
Cause: Health check fires before Spring Boot finishes starting
Fix: Wait 3-5 minutes then run docker compose up -d again
Note: This is normal behavior on WSL2 - not a real error



## Probelm 3: Owners page shows empty data
Causes: H2 in-memory database resets on every container restart
Fix: Add test data manually via http://localhost:8080 -> Find owners -> Add owner
Note: Expected behaviour locally - production uses RDS MySQL


## Probelm 4: AZURE_OPENAI_KEY warning in logs
Warning: The AZURE_OPENAI_KEY variable is not set
Causes: genai-service requires Azure credentials not set locally
Fix: Bot required for local testing - ignore this warning
Impact: genai-service AI chat unavailable locally - all other services work

## Problem 5: Port already in use
Error: Bind for 0.0.0.0:8080 failed: port is already allocated
Cause: Another process is using that port
Fix: sudo lsof -i :8080 to find the process, then kill it


### Problem 6: Docker not running
Error: Cannot connect to the Docker daemon
Fix: sudo service docker start


### Problem 7: Out of disk space
Error: no space left on device
Fix: Docker system prune -f (Remove unused images and containers)

### General Debugging Steps
1. docker compose ps (check which containers are running)
2. docker logs {container-name} --tail=50 (read the error)
3. docker compose down --remove-orphans (clean start)
4. docker compose up -d (restart)
5. Wait 5 minites and Check again


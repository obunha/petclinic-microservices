# CI/CD Documentation — Spring PetClinic Microservices

**Jira Ticket:** GPM-148  
**Author:** Ally Buruhani (Obunha)

---

## Overview

The Spring PetClinic Microservices project uses **GitHub Actions** for its CI/CD pipeline. Three workflows are in place, each serving a distinct stage of the development and delivery lifecycle.


## CI/CD Pipeline Overview
Tool: Github Actions
Trigger: Push to main branch of petclinic-microservices
Workflow file: .github/workflow/ci.yml


### Pipeline Steps
Step 1: Checkoutr sources code
Step 2: Set up Java (Temurin distribution)
Step 3: Configure AWS credentials from Github Secrets
Step 4: Login to Amazon ECR
Step 5: Build Docker images with Maven (-P buildDocker - Dmaven.test.skip=true)
Step 6: Tag each image with Git SHA
Step 7: Push all 8 images to ECR
Step 8: Clone petclinic-platform repo
Step 9: Update image tag in helm/petclinic/values.yaml
Step 10: Commit and push tag update to platform repo
Step 11: ArgoCD detects change and deploys automatically


## Github Secrets Required
AWS_ACCESS_KEY_ID: AWS credentials for ECR access
AWS_SECRET_ACCESS_KEY: AWS credentials for ECR access
AWS_REGION: us-east-1
AWS_ACCOUNT_ID: 12-digit AWS account number
PLATFORM_REPO_PAT: Github token to push to platform repo

## ArgoCD GitOps
ArgoCD watches petclinic-platform repo on Github
When image tag changes in values.yaml: ArgoCD detects it
ArgoCD automatically deplyos new version to EKS
No manual kubectl apply needed


## How to View Pipeline Runs
Go to: github.com/Archievers11-DevOps/petclinic-microdervices/actions
Click on any workflow run to see step-by-step details


## Team Walkthrough Steps
1. Show .githuv/workflows/ci.yml in Githubs
2. Show a recent successful run in Actions tab
3. Show ECR repositories with images tagged by Git SHA
4. Show ArgoCD dashboard: Sunced + Healthy
5. Show values.yaml in platform repo showing latest image tag

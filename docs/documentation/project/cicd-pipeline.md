# GPM-202: CI/CD Pipeline and GitHub Actions Process

## Pipeline Overview
Trigger: push to main branch
Tool: GitHub Actions
File: .github/workflows/ci.yml

## Pipeline Steps
1. Checkout code
2. Set up Java 17
3. Configure AWS credentials
4. Login to ECR
5. Build Docker images with Maven
6. Tag images with Git SHA
7. Push all 8 images to ECR
8. Clone platform repo
9. Update image tag in helm/petclinic/values.yaml
10. Commit and push to platform repo
11. ArgoCD auto-deploys to EKS

## ArgoCD GitOps
ArgoCD watches petclinic-platform repo
Detects changes in helm/petclinic/values.yaml
Automatically applies new deployment to EKS
Dashboard shows: Synced + Healthy

## Branch CI (team members)
Each team member has their own branch CI workflow
Runs on feature/GPM-* branches
Must pass before PR can be merged
Does not push to ECR or deploy to AWS

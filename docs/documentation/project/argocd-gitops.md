# GPM-257: ArgoCD GitOps Deployment Process

## What is GitOps?
GitOps means the Git repository is the single source of truth.
The cluster state always matches what is in the repo.
ArgoCD watches the repo and automatically applies any changes.

## ArgoCD Application Configuration
File: argocd/application.yml
Source repo: petclinic-k8s-platform
Source path: helm/petclinic
Target: EKS cluster, namespace petclinic
Sync policy: automated (prune + selfHeal)

## Deployment Flow
Developer pushes code to GitHub
  -> GitHub Actions builds Docker image
  -> GitHub Actions pushes image to ECR with Git SHA tag
  -> GitHub Actions updates image tag in values.yaml
  -> ArgoCD detects values.yaml change
  -> ArgoCD applies new Helm chart to EKS
  -> New pods replace old pods with zero downtime

## ArgoCD Sync States
Synced: cluster matches repo state exactly
OutOfSync: cluster differs from repo (change pending)
Unknown: ArgoCD cannot determine state

## ArgoCD Health States
Healthy: all resources running correctly
Progressing: deployment in progress
Degraded: one or more resources failed
Missing: resources expected but not found

## How to Access ArgoCD
kubectl get svc argocd-server -n argocd
Copy EXTERNAL-IP and open in browser
Login: admin / (password from argocd-initial-admin-secret)

# AWS Deployment Evidence — Documentation and Presentation

**Jira Ticket:** GPM-162  
**Author:** Ally Buruhani (obunha)  


---

## Overview

This document provides the evidence record for the AWS deployment of the Spring PetClinic Microservices application. It is structured for use in both documentation handover and team presentation. Each section identifies what evidence to capture, why it matters, and where screenshots or outputs should be attached.

---

## Evidence to Capture for Final Documentation


## Evidence 1: EKS Cluster Running
command: aws eks list-cluster --region us-east-1
Screenshot: shows petclinic-eks cluster
Save as: GPM-162-eks-cluster.png

## Evidence 2: All Pods Running
Command: kubectl get pods -n petclinic
Screenshot: 8 pods all in Running status
ave as: GPM-162-pods-ruuning.png

## Evidence 3: Live Application
Open Browser: https://eta-oko.com
Screenshot: Petclinic app loading with HTTPS
Save as: GPM-162-live-application.png

## Evidence 4: Ingress with ALB Address
Command: kubectl get ingress -n petclinic
Screenshot: shows ALB DNS name in ADDRESS column
save as: GPM-162-ingress-alb.png

## Evidence 5: ArgoCD Synced and Healthy
Open: ArgoCD UI
Screenshot: petclinic application showing Synced + Healthy
Save as: GPM-162-argocd-synced.png

### Evidence 6: ECR Repositories with Images
Open: AWS Console -> ECR
Screenshot: 8 repositories each with image tagged by Git SHA
Save as: GPM-162-ecr-images.png

### Evidence 7: RDS MySQL Running
Open: AWS Console -> RDS
Screenshot: petclinic-mysql instance in Available status
Save as: GPM-162-rds-running.png

### Evidence 8: Secrets Manager
Open: AWS Console -> Secrets Manager
Screenshot: petclinic/database-credentials secret
Save as: GPM-162-secrets-manager.png

## How to Request Evidence from Team
Osenat provides: ECR, RDS, EKS console screenshots
Greg provides: kubectl outputs, GitHub Actions screenshots
Sandra provides: browser screenshots of live application
Bigben provides: Grafana and Prometheus screenshots


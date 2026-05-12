# AWS Deployment Documentation and Handover Notes

**Jira Ticket:** GPM-163
**Author:** Ally Buruhani (Obunha)

---

## Overview

This document provides full handover notes for the AWS deployment of the Spring PetClinic Microservices application. It covers the infrastructure components, access procedures, operational runbooks, and responsibilities transferred to the receiving team.

---

## AWS Infrastructure Summary
Region: us-east-1 (N. Virginia)
Account owner: Osenant Alonge
All infrastructure created via Terraform (petclinic-k8s-platform/terraform/)

## Infrastructure Components
| Component | Name | details |
|-----------|------|---------|
| VPC | petclinic-vpc | 10.0.0.0/16, 2 public subnets |
| EKS Cluster | petclinic-eks | kubernetes 1.32, us-east-1 |
| Node Group | petclinic-eks-ng | 2x t3.small (min 1, max 3) |
| ECR | 8 repositories | one per microservices |
| RDS | petclinic-mysql | MySQL 8.0, db.t3.micro, 20GB |
| ALB | Auto-created | Via AWS Load Balancer Controller |
| Route 53 | eta-oko.com | A record -> ALB |
| ACM | SSL Certificate | Auto-renewing, us-east-1 |
| Secrets Manager | petclinic/database-credentials | DB username/password/endpoint |


## Deployment Order
Phase 1: Terraform apply (VPC + EKS +ECR + RDS) - 15-20 minutes
Phase 2: kubectl connect and install cluster add-ons
Phase 3: ArgoCD manifests applied (argoDC/)
Phase 4: Github Actions CI runs -> images pushed to ECR
Phase 5: ArgoCD deploys all 8 services automatically
Phase 6: ALB ingrss creates loab balancer
Phase 7: Route 53 A record points eta-oko.com to ALB

## HandOver Notes for Documentation
All terraform code: petclinic-k8s-platform/terraform/
All Helm charts: petclinic-k8s-platform/helm/petclinic/
All ArgoCD manifests: petclinic-k8s-platform/argocd/
CI/CD pipeline:  petclinic-micrioservices/.github/workflow/ci.yml
Monitoring: kube-prometheus-stack in monitoring namespace

## Cost Management
Running cost: Approximately dollar 0.22 per hour
ALWAYS run terraform destroyafter every session
Never leave cluster running overnight


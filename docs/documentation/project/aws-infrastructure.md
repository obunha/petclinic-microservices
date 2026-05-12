# GPM-203: AWS Infrastructure Deployment Approach

## Infrastructure as Code
All AWS resources created via Terraform
No manual AWS Console resource creation
Reproducible and version-controlled

## Terraform Modules
vpc: VPC, subnets, internet gateway, route tables
eks: EKS cluster, node group, IAM roles, OIDC provider, addons
ecr: 8 ECR repositories with lifecycle policies
rds: RDS MySQL, security group, Secrets Manager secret

## Deployment Sequence
terraform init -backend-config=backend.hcl
terraform plan -out=tfplan
terraform apply tfplan
# Creates all infrastructure in 15-20 minutes

## State Management
Terraform state stored in S3: petclinit-tf-state-achievers11
State locking via lockfile
Encrypted at rest

## Cost Control
Run terraform destroy after every practice session
Cost approximately dollar 0.22 per hour running

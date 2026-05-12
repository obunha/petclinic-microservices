# GPM-258: Terraform Infrastructure as Code Setup

## What Terraform Does
Creates all AWS infrastructure automatically from code.
No manual clicking in AWS Console needed.
Infrastructure is reproducible, version-controlled, and auditable.

## Files Structure
terraform/providers.tf:    AWS + Random providers, S3 backend
terraform/main.tf:         Calls all 4 modules
terraform/variables.tf:    Input variables (region, cluster name)
terraform/outputs.tf:      Output values (cluster name, ECR URLs)
terraform/backend.hcl:     S3 state bucket configuration
terraform/modules/vpc/:    Network infrastructure
terraform/modules/eks/:    Kubernetes cluster
terraform/modules/ecr/:    Container registry
terraform/modules/rds/:    Database

## Key Commands
terraform init -backend-config=backend.hcl   initialise
terraform fmt -recursive                      format code
terraform validate                            check syntax
terraform plan -out=tfplan                   preview changes
terraform apply tfplan                        create resources
terraform destroy                             remove all resources

## State Backend
S3 bucket: petclinit-tf-state-achievers11
State key: dev/petclinic/terraform.tfstate
Encryption: enabled
Locking: enabled via lockfile

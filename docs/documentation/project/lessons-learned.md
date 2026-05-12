# GPM-207: Lessons Learned and Knowledge Sharing Notes

## Technical Lessons

### Startup Order is Critical
config-server must start before everything else.
Wrong order causes cascading failures across all services.
Docker Compose handles this via depends_on healthcheck.
On WSL2, discovery-server takes 194 seconds — be patient.

### Secrets Must Never Be Hardcoded
Every credential in AWS Secrets Manager.
External Secrets Operator syncs to Kubernetes.
Never commit passwords, API keys, or tokens to GitHub.

### GitOps Keeps Things Consistent
ArgoCD ensures cluster always matches what is in the repo.
Manual kubectl apply breaks the GitOps flow.
Always change things via PR to the platform repo.

### terraform destroy Every Session
EKS costs money even when doing nothing.
Always destroy cluster after every practice session.
ECR images and Secrets Manager survive destroy — safe to keep.

## Process Lessons

### Feature Branches Prevent Conflicts
Each person works on their own branch.
Never commit directly to main.
CI validates before merge.
This prevented any broken builds on main.

### Jira-GitHub Integration Saves Time
Commit message GPM-226: ... auto-links to Jira.
No manual status updates needed.
Branch and PR automatically appear on the ticket.

### Documentation is Everyone's Responsibility
Each team member commits their own docs to their feature branch.
Documentation Lead (Obunha) compiles into final package.
Evidence screenshots captured by the person who did the work.

## Recommendations for Future Projects
Start Terraform destroy habit from day one.
Set up GitHub-Jira integration before first sprint.
Create branch protection rules before any code is merged.
Document as you go — not at the end.
Test locally with Docker Compose before deploying to AWS

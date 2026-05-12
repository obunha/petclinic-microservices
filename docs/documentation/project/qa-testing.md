# GPM-205: QA Testing Results and Bug Management Process

## QA Testing Results

### Local Docker Compose Testing
All 11 containers start successfully: PASS
config-server health: PASS
discovery-server health: PASS
All 6 URLs accessible in browser: PASS
Owner creation flow: PASS
Pet creation flow: PASS
Visit creation flow: PASS
Vets list loads: PASS

### CI/CD Testing
GitHub Actions builds on feature branches: PASS
Maven build completes without errors: PASS
Branch protection prevents direct push to main: PASS
PR template appears on new PRs: PASS

### Production Testing
https://eta-oko.com accessible: PASS
All 8 pods Running on EKS: PASS
ArgoCD Synced + Healthy: PASS
RDS MySQL connected: PASS

## Bug Management Process
Bugs created in Jira as Bug issue type
Labels: docker / aws / kubernetes / monitoring
Priority: Highest / High / Medium / Low
Assigned to relevant team member
Fixed via feature branch + PR
Closed after resolution verified by reporter

## Known Non-Bug Behaviours
Owners page empty locally: H2 in-memory DB — expected
AZURE_OPENAI_KEY warning: not set locally — expected
Slow startup on WSL2: normal for Spring Boot — expected

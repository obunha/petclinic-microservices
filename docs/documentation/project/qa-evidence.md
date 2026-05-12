# GPM-192: QA Evidence for Final Documentation and Presentation

## Evidence Collection Guide for Documentation Team

## Local Evidence (collected by Greg)
docker-compose-ps.png: all 11 containers running
localhost-8080-app.png: PetClinic app
localhost-8761-eureka.png: Eureka all services registered
localhost-3030-grafana.png: Grafana dashboard
localhost-9091-prometheus.png: Prometheus targets all UP
localhost-9411-zipkin.png: Zipkin traces

## CI/CD Evidence (collected by Greg)
github-actions-green.png: green CI build
pr-with-reviewers.png: PR with reviewers assigned

## AWS Evidence (collected by Osenat)
eks-cluster-nodes.png: 2 nodes Ready
pods-running.png: all 8 pods Running
argocd-synced-healthy.png: Synced + Healthy
ecr-repositories.png: 8 repos with images
rds-instance-running.png: MySQL Available
secrets-manager.png: petclinic/database-credentials

## Monitoring Evidence (collected by Bigben)
grafana-spring-boot-dashboard.png
prometheus-targets-all-up.png
zipkin-traces.png

## Live Application Evidence (collected by Sandra)
https-eta-oko-com.png: live app with HTTPS
owner-creation-flow.png: adding an owner works
vets-list.png: vets data loading

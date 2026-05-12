# GPM-259: Kubernetes Manifests and EKS Deployment Process

## Kubernetes Resources
All Kubernetes resources managed by Helm chart: helm/petclinic/
Applied to EKS via ArgoCD automatically

## Namespaces
petclinic:          All 8 application microservices
monitoring:         Prometheus, Grafana, Alertmanager
argocd:             ArgoCD GitOps controller
external-secrets:   External Secrets Operator

## Helm Chart Structure
helm/petclinic/Chart.yaml:              Chart metadata
helm/petclinic/values.yaml:             Image tags and config
helm/petclinic/templates/deployment.yaml:  Pod definitions
helm/petclinic/templates/service.yaml:     Service definitions
helm/petclinic/templates/podmonitor.yaml:  Prometheus monitoring

## Key Kubernetes Concepts Used
Deployment: manages pod replicas and rolling updates
Service (ClusterIP): internal service discovery
Ingress (ALB): external traffic routing with SSL
ConfigMap: non-sensitive configuration
Secret: sensitive configuration (from External Secrets Operator)
PodMonitor: tells Prometheus which pods to scrape

## Connect to EKS
aws eks update-kubeconfig --region us-east-1 --name petclinic-eks
kubectl get pods -n petclinic
kubectl get svc -n petclinic
kubectl get ingress -n petclinic

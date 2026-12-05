# Two-Tier Flask + MySQL on Kubernetes (Helm)

A production-standard two-tier web application deployed on Kubernetes using Helm charts, featuring a Flask backend and MySQL database with proper Secret/ConfigMap management.

## Architecture

Browser -> EC2:5000 -> kubectl port-forward -> flask-svc (ClusterIP:80) -> Flask Pods (:5000)
                                             -> mysql-svc (ClusterIP:3306) -> MySQL Pod (:3306)

## Tech Stack

- Backend: Python Flask
- Database: MySQL 8.0
- Container: Docker
- Orchestration: Kubernetes (Minikube)
- Package Manager: Helm 3
- Infra: AWS EC2 (Ubuntu)

## Project Structure

two-tier-app/
- app.py - Flask application
- requirements.txt - Python dependencies
- Dockerfile - Docker image build
- k8s/ - Raw kubectl manifests (v1 - legacy)
- two-tier-chart/ - Helm chart (v2 - current)
  - Chart.yaml
  - values.yaml - All configurable values
  - templates/ - Secret, ConfigMap, Deployments, Services, PVC

## Quick Start

### Prerequisites
- Docker installed
- Minikube running
- Helm 3 installed

### 1. Build Docker Image
docker build -t two-tier-flask:latest .
minikube image load two-tier-flask:latest

### 2. Deploy with Helm
helm install two-tier-app ./two-tier-chart

### 3. Access the App
kubectl port-forward svc/flask-svc 5000:80 --address 0.0.0.0 &

### 4. Create MySQL Table
kubectl exec -it <mysql-pod> -- mysql -u admin -padmin mydb -e "CREATE TABLE messages (id INT AUTO_INCREMENT PRIMARY KEY, message TEXT);"

## Why Helm over raw kubectl?

- kubectl: 6 separate apply commands, hardcoded credentials, edit each YAML
- Helm: Single helm install, Secret/ConfigMap, change only values.yaml, helm uninstall

## Current Limitations

- No Ingress Controller - using kubectl port-forward
- No RBAC - Secret accessible to anyone with cluster access
- No Liveness/Readiness Probes
- No Resource Limits (CPU/Memory)
- No Namespace Isolation - everything in default namespace
- Deployment for MySQL - should use StatefulSet
- No CI/CD Pipeline - manual build and deploy
- No External Secret Manager
- Single Replica MySQL - no high availability
- No Network Policies

## Future Roadmap

- Add Ingress Controller (Nginx) with TLS
- Implement RBAC to restrict Secret access
- Add Liveness and Readiness Probes
- Set Resource Quotas and Limits
- Use Namespaces for environment isolation
- Migrate MySQL to StatefulSet
- Integrate GitOps with ArgoCD
- Add 3-Tier Architecture (Frontend + Backend + Database)
- Set up CI/CD Pipeline (GitHub Actions)
- Add Prometheus + Grafana monitoring
- Implement Network Policies
- Integrate External Secret Manager (AWS Secrets Manager / Vault)
- Add Horizontal Pod Autoscaler (HPA)
- Deploy on AWS EKS (production cluster)

## Author

Masba Uddin Rumi
- GitHub: https://github.com/MasbaIUBAT
- LinkedIn: https://linkedin.com/in/masba-uddin-rumi

## License

This project is open source and available under the MIT License.

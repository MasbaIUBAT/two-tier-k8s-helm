# Helm Chart - 3-Tier Application (React + Django + MySQL + Nginx)

## What is This?

This is a **Helm Chart** that deploys a full 3-tier web application on Kubernetes with **one single command**.

Instead of running `kubectl apply -f` on 6 separate YAML files (like we did in `kubernetes/`), Helm packages everything together and lets you control the entire app from one file: `values.yaml`.

## What is Helm?

Think of Helm as a **package manager for Kubernetes** — like `apt` for Ubuntu or `npm` for Node.js.

| Without Helm (Raw Manifests) | With Helm |
|---|---|
| 6 separate YAML files | 1 chart, 1 command |
| Hardcoded values everywhere | All config in `values.yaml` |
| Change image? Edit multiple files | Change once in `values.yaml` |
| Delete resources one by one | `helm uninstall` removes everything |
| No version tracking | Helm tracks every revision |

## Architecture

```
Browser → Nginx (NodePort:30080) → Backend (Django:8000) → MySQL (3306)
                                 → Frontend (React:3000)
```

**4 Components:**
- **MySQL** — Database with persistent storage (PVC)
- **Backend** — Django REST API (gunicorn)
- **Frontend** — React app (serve)
- **Nginx** — Reverse proxy + static file server (NodePort)

## Chart Structure

```
3tier-chart/
├── Chart.yaml              # Chart metadata (name, version)
├── values.yaml             # All configurable values (the "switchboard")
└── templates/
    ├── secret.yaml         # DB passwords, Django secret key
    ├── configmap.yaml      # DB name, user, API server URL
    ├── mysql.yaml          # PVC + Deployment + Service
    ├── backend.yaml        # Deployment + Service
    ├── frontend.yaml       # Deployment + Service
    └── nginx.yaml          # Deployment (with initContainers) + Service
```

## How values.yaml Works

`values.yaml` is the **main switchboard**. Every template reads from it using `{{ .Values.xxx }}`.

**Example — changing the Docker image:**

In `values.yaml`:
```yaml
backend:
  image: masbauddin/3tier-backend:v1   # ← change to v2 here
```

In `templates/backend.yaml`:
```yaml
image: {{ .Values.backend.image }}     # ← automatically picks up v2
```

**One change in values.yaml → all templates update automatically.**

## How We Built This (Step by Step)

### Step 1: Deleted Raw Kubernetes Resources

Before deploying with Helm, we removed the raw manifest resources to avoid conflicts:

```bash
kubectl delete deploy nginx backend frontend database
kubectl delete svc nginx backend frontend database
kubectl delete configmap app-config
kubectl delete secret app-secret
kubectl delete pvc mysql-pvc
```

### Step 2: Installed Helm

```bash
sudo snap install helm --classic
helm version
```

### Step 3: Created Chart Structure

```bash
mkdir -p ~/3tier-app/helm/3tier-chart/templates
cd ~/3tier-app/helm/3tier-chart
```

### Step 4: Created Chart.yaml

```yaml
apiVersion: v2
name: 3tier-chart
description: A 3-tier app (React + Django + MySQL + Nginx) on Kubernetes
version: 1.0.0
appVersion: "v1"
```

### Step 5: Created values.yaml

Extracted all hardcoded values from the raw manifests into one central file:
- Docker images and ports
- Database credentials
- Django secret key

### Step 6: Converted Raw Manifests to Templates

Took each raw YAML file from `kubernetes/` and replaced hardcoded values with `{{ .Values.xxx }}` references.

**Example conversion:**

Raw manifest (before):
```yaml
image: masbauddin/3tier-backend:v1
```

Helm template (after):
```yaml
image: {{ .Values.backend.image }}
```

### Step 7: Deployed with One Command

```bash
helm install 3tier-app .
```

This single command created ALL resources:
- 1 Secret
- 1 ConfigMap
- 1 PVC
- 4 Deployments
- 4 Services

### Step 8: Post-Deploy Setup

```bash
# Run Django migrations
kubectl exec -it deploy/backend -- python manage.py migrate

# Create admin superuser
kubectl exec -it deploy/backend -- python manage.py createsuperuser --username rumi --email masba083@gmail.com

# Port-forward to access from browser
kubectl port-forward svc/nginx 8080:80 --address 0.0.0.0
```

### Step 9: Verified in Browser

- React App: `http://<EC2-PUBLIC-IP>:8080`
- Django Admin: `http://<EC2-PUBLIC-IP>:8080/admin/`

## Quick Start Guide

### Prerequisites
- Minikube running (`minikube start --driver=docker`)
- Helm installed (`sudo snap install helm --classic`)
- kubectl configured

### Deploy

```bash
cd 3tier-app/helm/3tier-chart

# Install the chart
helm install 3tier-app .

# Wait for all pods to be Running
kubectl get pods

# Run migrations
kubectl exec -it deploy/backend -- python manage.py migrate

# Create superuser
kubectl exec -it deploy/backend -- python manage.py createsuperuser

# Access the app
kubectl port-forward svc/nginx 8080:80 --address 0.0.0.0
```

### Manage

```bash
# Check release status
helm list

# Upgrade after changing values.yaml
helm upgrade 3tier-app .

# Rollback to previous version
helm rollback 3tier-app 1

# See revision history
helm history 3tier-app

# Uninstall everything
helm uninstall 3tier-app
```

## Key Concept: initContainers in Nginx

The Nginx pod uses **initContainers** to copy static files from the backend and frontend images before the main Nginx container starts.

```
[initContainer: copy-django-static] → copies Django static files → emptyDir volume
[initContainer: copy-react-static]  → copies React build files  → emptyDir volume
[main container: nginx]             → serves both via shared volumes
```

This solves the Docker Compose shared-volume problem in Kubernetes, where containers run in separate pods and can't share Docker volumes.

## Raw Manifests vs Helm — What Changed

| Aspect | Raw Manifests (`kubernetes/`) | Helm Chart (`helm/`) |
|---|---|---|
| Files | 6 separate YAMLs | 6 templates + values.yaml |
| Deploy | `kubectl apply -f` × 6 | `helm install 3tier-app .` |
| Config change | Edit each YAML file | Edit `values.yaml` only |
| Cleanup | Delete resources one by one | `helm uninstall 3tier-app` |
| Versioning | Manual tracking | Helm revision history |
| Rollback | Re-apply old YAMLs manually | `helm rollback 3tier-app 1` |

## Useful Commands

```bash
# List all Helm releases
helm list

# Check pod status
kubectl get pods

# Check services
kubectl get svc

# View pod logs
kubectl logs deploy/backend
kubectl logs deploy/nginx

# Access Django admin
# URL: http://<IP>:8080/admin/

# Upgrade the release
helm upgrade 3tier-app .

# Uninstall
helm uninstall 3tier-app
```

## Project Roadmap

| Step | Tool | Status |
|---|---|---|
| v1 | Docker Compose | Done |
| v2 | Kubernetes Raw Manifests | Done |
| **v3** | **Helm Charts** | **Done** |
| v4 | GitOps (ArgoCD) | Next |
| v5 | CI/CD Pipeline | Planned |

## Docker Images

- `masbauddin/3tier-backend:v1`
- `masbauddin/3tier-frontend:v1`
- `masbauddin/3tier-nginx:v1`
- `mysql:8.0` (official)

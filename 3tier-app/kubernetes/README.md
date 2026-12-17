# 3-Tier App — Kubernetes Raw Manifests (v2)

## Architecture

```
Browser → Nginx (NodePort:30080) → Backend (Django:8000) → MySQL (3306)
                                 → Frontend (React:3000)
```

**4 Pods running in Minikube:**

| Pod | Image | Port | Service Type |
|-----|-------|------|-------------|
| database | mysql:8.0 | 3306 | ClusterIP |
| backend | masbauddin/3tier-backend:v1 | 8000 | ClusterIP |
| frontend | masbauddin/3tier-frontend:v1 | 3000 | ClusterIP |
| nginx | masbauddin/3tier-nginx:v1 | 80 | NodePort (30080) |

## Manifest Files (Apply in this order)

| # | File | What it creates |
|---|------|----------------|
| 1 | `secret.yaml` | Passwords — MYSQL_ROOT_PASSWORD, MYSQL_PASSWORD, DB_PASSWORD, SECRET_KEY |
| 2 | `configmap.yaml` | Config — MYSQL_DATABASE, MYSQL_USER, DB_NAME, DB_USER, ENV_API_SERVER |
| 3 | `mysql.yaml` | PersistentVolumeClaim (1Gi) + Deployment + Service (name: database) |
| 4 | `backend.yaml` | Deployment (Django+Gunicorn) + Service (name: backend) |
| 5 | `frontend.yaml` | Deployment (React+serve) + Service (name: frontend) |
| 6 | `nginx.yaml` | Deployment (initContainers for static files) + Service (NodePort:30080) |

## Docker Compose vs Kubernetes — Key Differences

| Docker Compose | Kubernetes |
|---------------|------------|
| `.env` file | Secret + ConfigMap |
| `volumes: mysql_data:` | PersistentVolumeClaim (PVC) |
| Shared named volumes between containers | initContainers copy static files to emptyDir |
| `image:` + `build:` | Deployment (image only, no build) |
| `ports:` / `expose:` | Service (ClusterIP / NodePort) |
| `depends_on:` | Service DNS names (e.g., `database:3306`) |
| Service name = DNS hostname (automatic) | Service name = DNS hostname (same concept) |

## initContainers — Why We Need Them

In Docker Compose, nginx shares volumes with backend and frontend:
```yaml
# Docker Compose — shared volumes
volumes:
  - django_static_volume:/usr/src/app/django_files/static
  - react_static_volume:/usr/src/app/react_files/static
```

In Kubernetes, different Deployments (different pods) cannot share volumes directly. So nginx uses **initContainers** — temporary containers that run before the main container starts:

1. `copy-django-static` — runs backend image, copies `/usr/src/app/static/*` to emptyDir volume
2. `copy-react-static` — runs frontend image, copies `/usr/src/app/build/static/*` to emptyDir volume
3. Both initContainers finish and die
4. Nginx container starts and mounts both emptyDir volumes

## Quick Start — Run from Scratch

### Prerequisites
- EC2 instance (Ubuntu, 2 CPU, 8GB RAM recommended)
- Docker installed
- Minikube installed
- kubectl installed

### Step 1: Start Minikube (as non-root user)
```bash
# IMPORTANT: Do NOT run as root — Minikube refuses root with Docker driver
su - ubuntu
minikube start --driver=docker
```

### Step 2: Create manifest directory
```bash
mkdir -p ~/3tier-app/kubernetes
cd ~/3tier-app/kubernetes
```

### Step 3: Apply manifests in order
```bash
kubectl apply -f secret.yaml
kubectl apply -f configmap.yaml
kubectl apply -f mysql.yaml
kubectl apply -f backend.yaml
kubectl apply -f frontend.yaml
kubectl apply -f nginx.yaml
```

### Step 4: Wait for all pods to be Running
```bash
kubectl get pods
# Wait until all 4 pods show STATUS: Running (about 30-60 seconds)
```

### Step 5: Run Django migrations
```bash
kubectl exec -it deploy/backend -- python manage.py migrate
```

### Step 6: Create superuser
```bash
kubectl exec -it deploy/backend -- python manage.py createsuperuser
```

### Step 7: Access the app

**From EC2 (curl test):**
```bash
minikube service nginx --url
# Returns something like http://192.168.49.2:30080
curl http://192.168.49.2:30080
```

**From browser (port-forward):**
```bash
kubectl port-forward svc/nginx 8080:80 --address 0.0.0.0 &
# Then open: http://<EC2-PUBLIC-IP>:8080
# Admin panel: http://<EC2-PUBLIC-IP>:8080/admin/
```

> **Note:** Add port 8080 to EC2 Security Group inbound rules (Custom TCP, Anywhere-IPv4)

### Useful Commands
```bash
# Check all resources
kubectl get pods
kubectl get svc
kubectl get pvc
kubectl get secrets
kubectl get configmaps

# Check pod logs
kubectl logs deploy/database
kubectl logs deploy/backend
kubectl logs deploy/frontend
kubectl logs deploy/nginx

# Enter a pod
kubectl exec -it deploy/backend -- bash

# Delete everything and start over
kubectl delete -f nginx.yaml
kubectl delete -f frontend.yaml
kubectl delete -f backend.yaml
kubectl delete -f mysql.yaml
kubectl delete -f configmap.yaml
kubectl delete -f secret.yaml
```

## Problems Faced & Solutions

### Problem 1: Minikube refuses to start as root
```
Exiting due to DRV_AS_ROOT: The "docker" driver should not be used with root privileges.
```
**Solution:** Switch to non-root user:
```bash
su - ubuntu
minikube start --driver=docker
```

### Problem 2: Docker permission denied for ubuntu user
```
permission denied while trying to connect to the Docker daemon socket
```
**Solution:** Add user to docker group:
```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

### Problem 3: Minikube API server connection refused
```
Unable to connect to the server: dial tcp 192.168.49.2:8443: connect: connection refused
```
**Solution:** Delete old Minikube data, stop Docker Compose app to free resources, restart:
```bash
minikube delete
# Stop any Docker Compose apps consuming resources
minikube start --driver=docker
```

### Problem 4: Port-forward must run as the user who started Minikube
If you run `kubectl port-forward` as root but Minikube was started by ubuntu user, it won't find the cluster.
**Solution:** Always use the same user (ubuntu) for all kubectl commands.

## Environment Used

- EC2 Instance: i-063d02b70c03a43d6 (Ubuntu, 2 CPU, 7.6GB RAM, 100GB gp3)
- Minikube: v1.39.0
- Kubernetes: v1.37.0
- Docker images: Docker Hub (masbauddin/3tier-backend:v1, masbauddin/3tier-frontend:v1, masbauddin/3tier-nginx:v1)

## Roadmap

- [x] v1 — Docker Compose (see `../docker/`)
- [x] v2 — Kubernetes Raw Manifests (this folder)
- [ ] v3 — Helm Charts (see `../helm/`)
- [ ] v4 — GitOps with ArgoCD (see `../gitops/`)
- [ ] v5 — CI/CD Pipeline

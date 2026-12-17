# 3-Tier Application — Docker Compose Deployment (v1)

## Project Overview

A production-style **3-tier web application** running with Docker Compose:

| Layer      | Technology     | Container        |
|------------|---------------|-----------------|
| Frontend   | React (Node 16) | `3tier-frontend` |
| Backend    | Django + Gunicorn | `3tier-backend` |
| Database   | MySQL 8.0      | `mysql8`         |
| Proxy      | Nginx          | `3tier-nginx`    |

**Docker Hub Images:**
- `masbauddin/3tier-backend:v1`
- `masbauddin/3tier-frontend:v1`
- `masbauddin/3tier-nginx:v1`
- `mysql:8.0` (official)

## Roadmap

This is the starting point of a progressive Kubernetes learning journey:

```
Docker Compose (v1) ← YOU ARE HERE
    ↓
Kubernetes Raw Manifests
    ↓
Helm Charts
    ↓
GitOps (ArgoCD/Flux)
    ↓
CI/CD Pipeline
```

---

## Quick Start (5 Minutes)

### Prerequisites
- Docker & Docker Compose installed
- Minimum 2 CPU, 4GB RAM
- Port 80 and 3306 available

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/MasbaIUBAT/two-tier-k8s-helm.git
cd two-tier-k8s-helm/3tier-app/docker

# 2. Create .env from example
cp env.example .env
# Edit .env and set your own passwords

# 3. Start all services
docker-compose up -d

# 4. Wait 15 seconds for MySQL to initialize
sleep 15

# 5. Verify all 4 containers are running
docker ps

# 6. Run Django migrations
docker-compose exec backend python manage.py migrate

# 7. Create Django admin user
docker-compose exec backend python manage.py createsuperuser

# 8. Access the application
# Frontend: http://<your-ip>
# Django Admin: http://<your-ip>/api/admin/
```

### Stop the application
```bash
docker-compose down       # Stop containers (keep data)
docker-compose down -v    # Stop containers AND delete database
```

---

## Architecture

```
                    ┌──────────────────────────────────┐
                    │           NGINX (Port 80)        │
                    │        Reverse Proxy              │
                    └──────┬───────────────┬───────────┘
                           │               │
                    /api/* │               │ /*
                           │               │
                    ┌──────▼──────┐  ┌─────▼──────────┐
                    │   Django    │  │     React       │
                    │  Backend   │  │   Frontend      │
                    │ (Port 8000)│  │  (Port 3000)    │
                    └──────┬─────┘  └────────────────┘
                           │
                    ┌──────▼──────┐
                    │  MySQL 8.0  │
                    │ (Port 3306) │
                    └─────────────┘
```

- **Nginx** receives all traffic on port 80
  - Routes `/api/*` requests to Django backend
  - Routes everything else to React frontend
  - Serves static files for both frontend and backend
- **Django** handles API requests and admin panel
- **React** serves the frontend UI
- **MySQL** stores application data

---

## Problems Faced & Solutions

### Problem 1: Docker Compose Command Not Found
**Error:** `docker-compose: command not found`

**Cause:** Docker Compose v1 (standalone binary) was not installed. The system only had Docker Engine with the `docker compose` plugin (v2), but the project used `docker-compose` (v1 syntax).

**Solution:** Installed standalone Docker Compose binary:
```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

---

### Problem 2: No Space Left on Device
**Error:** `no space left on device` during `docker-compose build`

**Cause:** EC2 default EBS volume (8GB) was full — Docker images, layers, and build cache consumed all space.

**Solution:**
1. Resized EBS volume to 100GB via AWS Console (EC2 → Volumes → Modify)
2. Extended the partition and filesystem:
```bash
# Check device name (NVMe instances use /dev/nvme0n1, not /dev/xvda)
lsblk

# Extend partition
sudo growpart /dev/nvme0n1 1

# Extend filesystem
sudo resize2fs /dev/nvme0n1p1

# Verify
df -h
```

**Key Lesson:** On newer EC2 instances (Nitro-based), disk devices are named `/dev/nvme0n1` not `/dev/xvda`. Always run `lsblk` first to check the actual device name.

---

### Problem 3: Django SECRET_KEY Missing
**Error:** `django.core.exceptions.ImproperlyConfigured: Set the SECRET_KEY environment variable`

**Cause:** The original repo's `.env` file (simple_env_conf.env) did not include `SECRET_KEY`, but Django's `settings/dev.py` reads it with `env("SECRET_KEY")`.

**Solution:** Added `SECRET_KEY` to `.env` file:
```
SECRET_KEY=django-insecure-k3y-f0r-l0cal-t3st1ng-0nly-ch4ng3-1n-pr0d
```

**What is SECRET_KEY?** Django uses it for cryptographic signing — session cookies, CSRF tokens, password reset links. In production, it must be a long random string and kept secret.

---

### Problem 4: SECRET_KEY Still Not Reaching Backend
**Error:** Backend container kept crashing with the same SECRET_KEY error even after adding it to `.env`

**Cause (Two Issues):**
1. Leading whitespace before `SECRET_KEY` in `.env` file
2. `env_file: - .env` was missing from the backend service in `docker-compose.yml` — only the frontend service had it

**Solution:**
1. Removed whitespace: `sed -i 's/^[[:space:]]*//' .env`
2. Added `env_file: - .env` to the backend service in docker-compose.yml

**Key Lesson:** In Docker Compose, environment variables from `.env` are only available for variable substitution in the YAML file itself (`${VAR}`). To pass them INTO a container, you need `env_file:` in that service's config.

---

### Problem 5: DB_NAME, DB_USER, DB_PASSWORD Missing
**Error:** Backend crashed because Django settings needed `DB_NAME`, `DB_USER`, `DB_PASSWORD`

**Cause:** Django's `dev.py` reads database config from env vars (`env("DB_NAME")` etc.), but `.env` only had `MYSQL_*` variables.

**Solution:** Added matching variables to `.env`:
```
DB_NAME=docker
DB_USER=docker
DB_PASSWORD=SuperDockerPassword3306!!!
```

---

### Problem 6: Frontend Node.js Compatibility
**Error:** `SyntaxError: Unexpected token '.'` — optional chaining operator (`?.`) not supported

**Cause:** Original Dockerfile used `node:12.18.3-alpine3.9`, which doesn't support modern JavaScript syntax (optional chaining was added in Node 14).

**Solution:** Updated `Frontend/Dockerfile`:
- Changed `node:12.18.3-alpine3.9` → `node:16-alpine` (both builder and runtime stages)
- Changed `python` → `python3` in apk add command (Alpine 3.x removed `python` package)

---

### Problem 7: Django DisallowedHost
**Error:** `DisallowedHost at / — Invalid HTTP_HOST header: '54.205.55.246'`

**Cause:** Django's `ALLOWED_HOSTS` was empty by default. When accessing via EC2 public IP, Django rejected the request.

**Solution:** Added to `Backend/django_backend/django_backend/settings/dev.py`:
```python
ALLOWED_HOSTS = ["*"]
```

**Note:** `ALLOWED_HOSTS = ["*"]` is fine for development. In production, list specific domains.

---

### Problem 8: MySQL 8.4 Incompatibility
**Error:** `unknown variable 'default-authentication-plugin=mysql_native_password'`

**Cause:** `image: mysql:8` in docker-compose.yml pulled MySQL 8.4 (latest 8.x), which removed the `--default-authentication-plugin` option. This option was deprecated in 8.0 and completely removed in 8.4.

**Solution:**
1. Pinned MySQL version: changed `image: mysql:8` → `image: mysql:8.0`
2. Cleared corrupted data volume: `docker-compose down -v`
3. Restarted: `docker-compose up -d`

**Key Lesson:** Always pin specific versions in docker-compose.yml (e.g., `mysql:8.0`, not `mysql:8`). The `latest` or major version tags can break your setup when a new minor/major version is released.

---

### Problem 9: manage.py Path Inside Container
**Error:** `python: can't open file '/usr/src/app/django_backend/manage.py'`

**Cause:** Used wrong path. The Dockerfile copies the project to `/usr/src/app/`, so `manage.py` is at `/usr/src/app/manage.py`, not nested deeper.

**Solution:**
```bash
# Correct command
docker-compose exec backend python manage.py migrate

# NOT this
docker-compose exec backend python django_backend/manage.py migrate
```

---

## EC2 Setup Notes

**Instance used for development:**
- Instance type: 2 vCPU, 7.6 GB RAM (t-series)
- OS: Ubuntu
- EBS: 100GB gp3
- Security Group: Allow inbound port 80 (HTTP) and 22 (SSH)

**Software installed:**
- Docker Engine
- Docker Compose (standalone v5.8.1)
- Minikube (for later Kubernetes steps)
- kubectl (for later Kubernetes steps)

---

## Original Source

This project is based on [ceci-aguilera/django-react-nginx-mysql-docker](https://github.com/ceci-aguilera/django-react-nginx-mysql-docker) with the following modifications:
- Fixed MySQL version pinning (8.0)
- Fixed Node.js version (16-alpine)
- Fixed Django environment variable configuration
- Added ALLOWED_HOSTS for remote access
- Pre-built images pushed to Docker Hub

---

## Author

**Masba Uddin Rumi**
- GitHub: [MasbaIUBAT](https://github.com/MasbaIUBAT)
- LinkedIn: [masba-uddin-rumi](https://linkedin.com/in/masba-uddin-rumi)

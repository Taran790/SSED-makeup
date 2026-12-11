# TaskFlow — Full-Stack Containerized Application (Docker, Compose & Kubernetes)

## 1. Project Overview

TaskFlow is a full-stack task management web application built with React, Vite, Express, PostgreSQL, and Redis. Users can register, authenticate with JWTs, create/update/delete tasks, and inspect Redis response caching (`postgres` vs `redis-cache`).

---

## 2. Application Architecture

| Component | Technology | Port | Role |
|---|---|---|---|
| Frontend | React 18 + Vite 5 served by Nginx (`1.27-alpine`) | `80` | Serves the SPA and reverse-proxies `/api/` and `/health` to `http://backend:3000` |
| Backend | Node.js 20 (`express`, `pg`, `redis`, `jsonwebtoken`, `bcryptjs`) | `3000` | REST API listening on `0.0.0.0:3000` |
| Database | PostgreSQL (`16-alpine`) | `5432` | Persistent storage for `users` and `tasks` (`backend/db/init.sql`) |
| Cache | Redis (`7-alpine`) | `6379` | Caches `GET /api/tasks` per user for 30 seconds |

All inter-service communication uses Docker Compose / Kubernetes DNS service names (`postgres`, `redis`, `backend`) rather than `localhost`.

---

## 3. Prerequisites

- Docker Desktop (Docker Engine + Docker Compose v2)
- Docker Hub account (`tarrrrannnnnn`)
- `kubectl` and `minikube` (Docker driver)
- Git and Node.js 20+ (optional, for running `tests/api.test.js` locally)

Configure local environment variables before running Compose:

```bash
cp .env.example .env
# Edit .env with strong POSTGRES_PASSWORD and JWT_SECRET values
```

---

## 4. Docker Build Instructions

Build the backend and frontend images from the repository root:

```bash
docker build -t tarrrrannnnnn/backend:latest ./backend
docker build -t tarrrrannnnnn/frontend:latest ./frontend
```

- `backend/Dockerfile`: Single-stage production build using `node:20-alpine`, `npm install --omit=dev`, non-root `node` user, exposes port `3000`.
- `frontend/Dockerfile`: Multi-stage build using `node:20-alpine` (`npm run build`) and `nginx:1.27-alpine` with `frontend/nginx.conf`, exposes port `80`.

---

## 5. Docker Compose Instructions

Start all four services on the custom bridge network (`taskflow-network`) with persistent named volume `taskflow_postgres_data` and a PostgreSQL `pg_isready` health check:

```bash
docker compose up -d --build
```

Verify running services, network, volume, and health:

```bash
docker compose ps
docker compose logs --tail=30
docker network ls
docker volume ls
curl http://localhost/health
```

Access the application in a browser at `http://localhost`.

---

## 6. Docker Hub Publishing Instructions

Log in to Docker Hub and push both tagged images:

```bash
docker login
docker push tarrrrannnnnn/backend:latest
docker push tarrrrannnnnn/frontend:latest
```

Verify pull availability:

```bash
docker pull tarrrrannnnnn/backend:latest
docker pull tarrrrannnnnn/frontend:latest
```

Published image URLs:
- Frontend: `https://hub.docker.com/r/tarrrrannnnnn/frontend`
- Backend: `https://hub.docker.com/r/tarrrrannnnnn/backend`

---

## 7. Published-Image Deployment

Stop the build-based Compose stack (retaining volumes) and deploy using `docker-compose.deploy.yml`, which pulls `tarrrrannnnnn/frontend:latest` and `tarrrrannnnnn/backend:latest` without any `build:` directives:

```bash
docker compose down
docker compose -f docker-compose.deploy.yml up -d
docker compose -f docker-compose.deploy.yml ps
```

---

## 8. PostgreSQL Persistence Verification

Verify that PostgreSQL records survive container removal and recreation via the named volume `taskflow_postgres_data`:

```bash
# 1. Insert data via the UI or API, then query PostgreSQL:
docker compose -f docker-compose.deploy.yml exec -T postgres psql -U taskflow_user -d taskflow -c "SELECT id, title, status FROM tasks;"

# 2. Stop and remove only the postgres container:
docker compose -f docker-compose.deploy.yml stop postgres
docker compose -f docker-compose.deploy.yml rm -f postgres

# 3. Recreate only the postgres container:
docker compose -f docker-compose.deploy.yml up -d postgres

# 4. Verify the original rows remain intact:
docker compose -f docker-compose.deploy.yml exec -T postgres psql -U taskflow_user -d taskflow -c "SELECT id, title, status FROM tasks;"
```

---

## 9. Kubernetes Deployment

Create a local `k8s/secret.yaml` from `k8s/secret.yaml.example` (ignored by Git via `.gitignore`):

```bash
cp k8s/secret.yaml.example k8s/secret.yaml
# Replace POSTGRES_PASSWORD and JWT_SECRET with secure values
```

Start Minikube and apply all manifests in `k8s/`:

```bash
minikube start --driver=docker
kubectl apply -f k8s/
```

Manifests in `k8s/`:
- `postgres.yaml`: `ConfigMap` (`postgres-init-sql`), `PersistentVolumeClaim` (`postgres-pvc`), Deployment, and `ClusterIP` Service (`postgres:5432`).
- `redis.yaml`: Deployment and `ClusterIP` Service (`redis:6379`).
- `backend.yaml`: Deployment (`replicas: 1`, `tarrrrannnnnn/backend:latest`) referencing `taskflow-secret`, plus `ClusterIP` Service (`backend:3000`).
- `frontend.yaml`: Deployment (`replicas: 1`, `tarrrrannnnnn/frontend:latest`) and `NodePort` Service (`frontend:80`, `nodePort: 30080`).
- `secret.yaml.example`: Template for `taskflow-secret` (`k8s/secret.yaml` is gitignored).

---

## 10. Kubernetes Verification

Check pods, deployments, services, and secrets:

```bash
kubectl get pods
kubectl get deployments
kubectl get svc
kubectl get secrets
```

Open the application in the browser:

```bash
minikube service frontend
# or:
kubectl port-forward svc/frontend 8080:80
```

Verify Kubernetes self-healing by deleting only the backend pod and watching it recreate automatically:

```bash
kubectl get pods
kubectl delete pod <backend-pod-name>
kubectl get pods -w
```

---

## 11. Cleanup Instructions

Stop Docker Compose without removing database volumes:

```bash
docker compose -f docker-compose.deploy.yml down
```

Remove Kubernetes resources or stop Minikube:

```bash
kubectl delete -f k8s/
minikube stop
```

To remove persistent volumes as well (destructive):

```bash
docker compose -f docker-compose.deploy.yml down -v
```

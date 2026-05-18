# DevDeck

A multi-service developer-productivity platform — built progressively as a hands-on DevOps learning project.

The app itself (task/bookmark/notes manager) is deliberately boring. The point is everything *around* the app: containers, CI/CD, observability, deployment, hardening.

## Stack (target state, end of Phase 12)

- **Backend API** — FastAPI (Python 3.12)
- **Worker** — ASP.NET Core (.NET 8) background service for async jobs
- **Frontend** — React + Vite (static, served via nginx)
- **Database** — PostgreSQL 16
- **Cache / queue** — Redis 7
- **Edge** — Nginx reverse proxy + TLS
- **Observability** — Prometheus + Grafana + Loki
- **CI/CD** — GitHub Actions → GHCR
- **Orchestration** — Docker Compose (early phases), then Kubernetes (k3s)

## Learning roadmap

| Phase | Topic | Status |
|---|---|---|
| 1 | Basic Docker | in progress |
| 2 | Dockerfile mastery | — |
| 3 | Docker Compose | — |
| 4 | Networking & Volumes | — |
| 5 | Multi-container architecture | — |
| 6 | CI/CD with GitHub Actions | — |
| 7 | Container Registry | — |
| 8 | Cloud deployment | — |
| 9 | Reverse proxy with Nginx | — |
| 10 | Monitoring & Logging | — |
| 11 | Production hardening | — |
| 12 | Intro to Kubernetes | — |

Phase walkthroughs live in [`docs/phases/`](docs/phases/).

## Project layout

```
backend/      FastAPI service
worker/       ASP.NET Core worker
frontend/     React app
nginx/        Edge reverse proxy
docker/       Shared Docker helpers
infra/        IaC (Terraform later)
kubernetes/   k8s manifests (Phase 12)
monitoring/   Prometheus / Grafana / Loki configs
scripts/      Operational scripts
docs/
  phases/     One markdown per learning phase
  runbooks/   What to do when X breaks
  adr/        Architecture Decision Records
```

## Quickstart (will work from Phase 3 onward)

```bash
docker compose up
```

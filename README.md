# study-app

CI/CD and GitOps for a containerized web application - from pull request to production deployment on Kubernetes.

The focus of this repository is the automation built around it: testing, security scanning, semantic releases, container publishing, and GitOps-driven deployment. The application is a simple study session tracker (Flask frontend, FastAPI backend).

GitOps manifests live in a separate repository: [study-app-gitops](https://github.com/dylunabadylu/study-app-gitops).

---

## CI/CD Pipeline

Every change goes through a fully automated pipeline before it can reach a cluster.

### On pull request

- Lint with **ruff** (format + check)
- Unit tests with **pytest** - 80% coverage required
- Docker image build
- Container vulnerability scan with **Trivy**
- End-to-end tests on a temporary **k3d** cluster (backend API + frontend integration)

### On merge to main

**release-please** manages semantic versioning independently for the backend and frontend. When a release is created:

1. Docker images are built and pushed to **GitHub Container Registry** (ghcr.io)
2. Image tags are updated in the [study-app-gitops](https://github.com/dylunabadylu/study-app-gitops) repository via an automated pull request
3. On merge, **FluxCD** detects the change and reconciles the cluster state

```
PR → lint + tests + e2e → merge
              │
              ▼
       release-please tag
              │
              ▼
      docker build + push (GHCR)
              │
              ▼
  update image tags in gitops repo (PR)
              │
              ▼
      merge → Flux reconciles cluster
```

Separate release tracks (`backend-vX.Y.Z` / `frontend-vX.Y.Z`) allow independent deployments of each service.

---

## App Architecture

```
┌─────────────────┐        HTTP        ┌──────────────────┐
│    Frontend     │ ─────────────────► │     Backend      │
│  Flask · :22111 │                    │ FastAPI · :22112  │
└─────────────────┘                    └──────────────────┘
        │                                       │
        └───────────────────────────────────────┘
                     Kubernetes (k3d)
                Namespaced · Kustomize overlays
```

Both services use Alpine-based images and run as non-root, with resource limits defined in manifests.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Application | Python 3.13, FastAPI, Flask |
| Packaging | uv, hatchling |
| Containers | Docker (multi-stage builds) |
| Orchestration | Kubernetes, Kustomize (base/dev/prod overlays) |
| CI/CD | GitHub Actions |
| GitOps | FluxCD |
| Local cluster | k3d |
| Dev environment | DevContainers, mise |
| Code quality | ruff, pytest, Trivy |
| Release management | release-please |

---

## Repository Structure

```
study-app/
├── src/
│   ├── backend/          # FastAPI application
│   └── frontend/         # Flask application
├── kubernetes/
│   ├── manifests/        # Kustomize base + dev overlay
│   ├── e2e_test.py       # End-to-end test suite
│   └── setup_*           # Cluster setup scripts
├── .github/
│   └── workflows/        # CI/CD pipeline definitions
├── scripts/              # Setup and utility scripts
└── mise.toml             # Dev environment tooling
```

---

## Local Development

The project uses [mise](https://mise.jdx.dev/) to manage tools and tasks, and a **DevContainer** for a consistent local environment with Docker-in-Docker and port forwarding pre-configured.

```bash
# Spin up a local k3d cluster and deploy the app
mise run k8s-setup-local
```

| Task | Description |
|---|---|
| `k8s-setup-local` | Full cluster with locally built images |
| `k8s-setup-minimal` | Minimal cluster for quick testing |
| `k8s-setup-gitops` | Cluster bootstrapped with Flux |
| `e2e-test` | Run end-to-end tests on the Kubernetes deployment |
| `setup-keys` | Set up SSH deploy key for GitOps repository |

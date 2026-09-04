# Deployment

Full technical detail lives in [documentation.md](https://github.com/mnshchtri/infra-eye/blob/main/documentation.md#-deployment-guide) — this page is the quick-reference summary. Images are pulled from `ghcr.io/mnshchtri/infra-eye`.

## Option A: Kubernetes (recommended)

Deploys InfraEye, Postgres, Redis, and the MCP sidecar into the `infra-eye` namespace via Kustomize (`k8s/`), using a direct `NodePort` to avoid Docker networking conflicts.

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml   # or wherever your kubeconfig lives
curl -fsSL https://raw.githubusercontent.com/mnshchtri/infra-eye/main/install-k8s.sh | bash
```

## Option B: Docker Compose

```bash
curl -fsSL https://raw.githubusercontent.com/mnshchtri/infra-eye/main/install.sh | bash
```

Runs the whole stack via `docker-compose.yml` (postgres, redis, backend+frontend image, mcp-init/mcp-server).

## Option C: Desktop app

See [[Desktop App]] for the full self-contained single-user install (no Docker/Postgres/Redis).

## Updating an existing install (Docker Compose)

```bash
cd ~/infra-eye
chmod +x reload.sh
./reload.sh
```

This pulls the latest `main`, checks for host-level `.env` changes, runs `docker compose up -d --build --force-recreate`, and prunes dangling images afterward.

## Persistence

| What | Where |
|---|---|
| Database | `/var/lib/postgresql/data` (Docker volume or K8s PVC) |
| Kubeconfig for MCP sidecar | `emptyDir` or local bind mount, synced automatically |

## First login

```
username: admin
password: infra123
```

> **Change this immediately** after first login via the User Management panel.

See also: [[Architecture]] · [[Security]]

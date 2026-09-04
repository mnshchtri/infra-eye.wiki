# Architecture

## The Distributed Bridge pattern

InfraEye does not require agents on target systems. Instead, the backend holds:

- A pool of **SSH connections** to Linux servers (`backend/internal/ssh/client.go`)
- **Kubernetes client-go connections** built from stored kubeconfigs (`backend/internal/k8s/client.go`)

Results stream to the frontend over WebSockets. This "expose, don't abstract" philosophy is a deliberate design constraint, not an accident — see [Design Principles](https://github.com/mnshchtri/infra-eye/blob/main/docs/DESIGN_PRINCIPLES.md) for the full rationale. In practice it means:

- **No state caching** — every view queries actual system state; metrics/logs stream live rather than being stored-and-served
- **Real error messages passed through verbatim** — the UI doesn't smooth over what SSH or kubectl actually said
- **Ad-hoc, not declarative** — InfraEye is not a configuration management tool. It doesn't enforce desired state or fight with Ansible/Terraform/Puppet; it executes commands and shows you what's there
- **Zero footprint** — no daemons on monitored servers, SSH connections created/destroyed on demand

## Backend layout (`backend/internal/`)

| Package | Responsibility |
|---|---|
| `cmd/server/main.go` | Entrypoint; wires config, DB, OIDC, MCP sync, seeding, collectors, healing engine |
| `httpapi/routes.go` | Full REST (`/api`) + WebSocket (`/ws`) route table — over 100 endpoints |
| `config/` | Env-driven config (`.env` in dev), single global `config.C` |
| `db/` | GORM connection + auto-migration |
| `models/` | All GORM models in one file — `User`, `Server`, `Resource`, `Metric`, `LogEntry`, `AlertRule`, `HealingAction`, `ChatMessage/Thread`, `AgentRun/Step`, `GitSyncRun`, and more |
| `middleware/auth.go` | JWT auth (`Authorization: Bearer` header or `?token=` query param for WebSocket upgrades), plus `RequireRole(...)` gating |
| `handlers/` | One file per resource area — servers, resources, metrics, logs, kubectl, mcp, ai, alerts, networking, oidc, users, auth, agent, gitsync, audit |
| `k8s/` | client-go wrapper using per-server stored kubeconfigs |
| `mcp/config_manager.go` | Merges every Kubernetes server's kubeconfig into one master file for the MCP sidecar |
| `healing/engine.go` | Ticks every 60s, evaluates enabled `AlertRule`s, executes SSH remediation on trigger, respects per-rule cooldown |
| `ws/hub.go` | Generic pub/sub `Hub`/`Client`/room abstraction reused by log streaming, metrics streaming, and alert broadcast |
| `resources/gateway.go` | Proxies connectivity tests/queries for cataloged `Resource`s (DBs, HTTP services, TCP) through an optional external gateway |
| `alerts/notifier.go` | Slack/Google Chat webhook notifications |
| `agent/` | Multi-provider LLM dispatch backing the Agent flow-builder (`claude.go`, `localllm.go`) |
| `audit/` | Cluster/hardening/kernel compliance auditing |
| `gitsync/` | Infrastructure-as-Code Git-sync/reconcile engine |
| `updater/` | Desktop app self-update, per-OS apply logic |

## Frontend layout (`frontend/src/`)

- `App.tsx` — route table; authenticated pages nested under a `PrivateRoute`-guarded `Layout`
- `api/client.ts` — single axios instance; JWT from `localStorage` attached to every request, 401 clears it and redirects to `/login`; `buildWsUrl(path)` derives matching `ws(s)://` URLs
- `store/` — Zustand stores (`authStore`, `toastStore`, `uiStore`) — no Redux/Context state layer
- `pages/` — one component per route, mirroring the backend's per-resource handler split
- `components/k8s/` — the Kubernetes "Lens" resource explorer, cluster grid, MCP terminal, port-forward modal, pulse dashboard

## Auth model

Two login paths converge on the same JWT: local username/password (`handlers/auth.go`) and OIDC/SSO (`handlers/oidc.go` — Keycloak/Auth0/Okta/Azure AD, see [[Security]]). Roles are `admin` > `devops` > `trainee` > `intern`, checked per-route via `middleware.RequireRole(...)` directly in the route table — there's no per-handler role logic, so permissions are fully visible by reading `httpapi/routes.go`.

## MCP sidecar

`kubernetes-mcp-server` is a separate process (native binary in dev, Docker container otherwise) exposing Kubernetes tools over JSON-RPC/SSE, consumed by `handlers/mcp.go` and the AI assistant for cluster troubleshooting. It reads the merged kubeconfig produced by `mcp/config_manager.go` — if cluster connections seem stale after adding/editing a Kubernetes server, check that sync ran.

See also: [[Development Setup]] · [[Deployment]] · [[AI Assistant]]

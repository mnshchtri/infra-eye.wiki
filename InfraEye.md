# InfraEye

**InfraEye** is an agentless observability platform for Linux servers and Kubernetes clusters — a Go backend paired with a React/TypeScript frontend, built to manage infrastructure without installing agents on every target system.

## What it does

- **Server monitoring** — connects to Linux servers over SSH, streams live metrics and logs, no agent install required
- **Kubernetes management** — a full cluster explorer ("Lens"-style resource browser, pod/node terminals, port-forwarding) built on per-server stored kubeconfigs, plus an MCP sidecar for AI-assisted cluster troubleshooting
- **Self-healing & alerting** — a rules engine evaluates alert conditions against live metrics/logs and can execute SSH remediation commands automatically, with Slack/Google Chat notifications
- **AI assistant ("Netra")** — a DevSecOps copilot with per-user API keys across OpenRouter, DeepSeek, Anthropic, Gemini, Mistral, or a self-hosted local LLM endpoint
- **Security auditing** — kernel CVE scanning, seer security posture, and resource-level securityreview
- **Read-only kubeconfig sharing** — generate sco cluster credentials to hand to developers without exposing full admin access
- **Infrastructure-as-Code sync** — a Git-sync en state against a Git repo
- **Desktop app** — a self-contained Wails build (macOS/Linux/Windows) with no Docker/Postgres/Redis dependency, including
in-app self-update

## Architecture at a glance

InfraEye uses a **distributed bridge** pattern rathe backend holds a pool of SSH connections toLinux servers and Kubernetes client-go connections built from stored kubeconfigs, streaming results to the frontend over
WebSockets. This "expose, don't abstract" philosoonstraint — real error messages are passed through verbatim rather than smoothed over, and there's no hidden state caching layer between the backend and the actual
infrastructure it's showing you.

**Backend** (`backend/internal/`): Gin REST API + JWT auth with role-based access (`admin` >`devops` > `trainee` > `intern`), OIDC/SSO support (Keycloak/Auth0/Okta/Azure AD), and a dedicated MCP config manager that
merges every Kubernetes server's kubeconfig into the `kubernetes-mcp-server` sidecar.

**Frontend** (`frontend/src/`): Vite + React + Zur route, mirroring the backend's per-resourcehandler split.

## Getting started

\`\`\`bash
make infra              # start postgres + redis
make backend-install    # cd backend && go mod tidy
make frontend-install   # cd frontend && npm inst
make backend            # run Go server
make frontend           # run Vite dev server
\`\`\`

Or for a full local run including the MCP sidecar: `make dev` (runs `./dev.sh`).

Default seeded login: `admin` / `infra123`.

For a fully containerized stack, see `docker-compose.yml`, or install via `install.sh` (Docker Compose) / `install-k8s.sh`
(Kustomize) — images are published to `ghcr.io/mn

## Desktop app

A self-contained desktop build (no Docker/Postgre on every `desktop-v*` release for macOS (AppleSilicon), Linux, and Windows:

- **macOS**: `brew tap mnshchtri/infra-eye && brew install --cask infra-eye`
- **Linux (Arch/Omarchy)**: download `InfraEye-Li[Releases](https://github.com/mnshchtri/infra-eye/releases) and `sudo pacman -U`
- **Linux (Debian/Ubuntu)**: download `InfraEye-L
- **Windows**: download `InfraEye-Windows-amd64.exe`

The desktop app includes an in-app "Check for Updates" that downloads and installs new releases automatically.

## Wiki contents

- [[Architecture]] — deeper dive into the backend/frontend layout and the distributed bridge pattern
- [[Development Setup]] — local dev environment, rized stack
- [[Deployment]] — Docker Compose and Kubernetes (Kustomize) production deploys
- [[Desktop App]] — Wails build, packaging (AUR/He internals
- [[AI Assistant]] — Netra copilot configuration, supported providers, and system prompt design
- [[Security]] — auth model, OIDC integration, an

## Links

- [Main repository](https://github.com/mnshchtri/
- [documentation.md](https://github.com/mnshchtri/infra-eye/blob/main/documentation.md) — deployment/architecture deep-dive
- [Design Principles](https://github.com/mnshchtrESIGN_PRINCIPLES.md)
- [OIDC Integration Guide](https://github.com/mnshchtri/infra-eye/blob/main/docs/OIDC_INTEGRATION.md)
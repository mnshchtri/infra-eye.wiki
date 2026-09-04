# Development Setup

## Hybrid mode (recommended) — DB/Redis in Docker, app native

```bash
make infra              # start postgres + redis in Docker
make backend-install    # cd backend && go mod tidy
make frontend-install   # cd frontend && npm install
make backend            # run Go server: cd backend && go run ./cmd/server/main.go
make frontend           # run Vite dev server: cd frontend && npm run dev
```

## Full-stack local run (with MCP/Kubernetes tooling)

```bash
make dev
```

This runs `./dev.sh`, which starts infra, the MCP server (native `kubernetes-mcp-server` binary if it's on `PATH`, otherwise falls back to Docker), the backend, and the frontend together.

## Build

```bash
make build   # builds backend/bin/server and frontend/dist
make clean   # removes build artifacts
```

Frontend individually:
```bash
cd frontend
npm run build    # tsc -b && vite build
npm run lint      # ESLint
npm run preview
```

Backend individually:
```bash
cd backend
go build -o ./bin/server ./cmd/server/main.go
go vet ./...
```

**Note:** there are currently no automated tests in this repo beyond a couple of targeted `*_test.go` files (`internal/gitsync/sync_test.go`, `internal/handlers/mcp_test.go`) — don't assume broad test coverage exists.

## Default login

Seeded by `backend/internal/seed/seed.go`:

```
username: admin
password: infra123
```

## Requirements

- Go 1.25+
- Node.js 20+
- Docker (for Postgres/Redis in hybrid mode, or the full containerized stack)
- Wails v2 CLI (only needed for desktop builds — see [[Desktop App]])

See also: [[Architecture]] · [[Deployment]]

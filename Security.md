# Security

## Auth model

Two independent login paths converge on the same JWT:

- **Local username/password** (`handlers/auth.go`)
- **OIDC/SSO** (`handlers/oidc.go`) — Keycloak, Auth0, Okta, or Azure AD. Full setup walkthrough: [OIDC Integration Guide](https://github.com/mnshchtri/infra-eye/blob/main/docs/OIDC_INTEGRATION.md)

Roles: `admin` > `devops` > `trainee` > `intern`, enforced per-route via `middleware.RequireRole(...)` directly in `httpapi/routes.go` — there's no scattered per-handler role logic, so the full permission surface is visible by reading the route table in one place.

JWT is read from the `Authorization: Bearer` header, or a `?token=` query param for WebSocket upgrades (browsers can't set custom headers on the WS handshake).

Deactivated accounts are rejected at login and on every subsequent request; a WebSocket session sweeper (`StartWSSessionSweeper`) closes any open sockets belonging to an account that becomes deactivated mid-session, since a socket authenticates once at handshake and never re-enters the auth middleware.

## Read-only Kubernetes access

Settings → a cluster's ServiceAccounts page → **Read-only access** lets an admin generate a scoped, time-limited kubeconfig to hand to a developer without exposing full cluster-admin credentials.

Generated resources live in a dedicated `read-only` namespace (ClusterRole `read-only`, ServiceAccount prefix `read-only-`) rather than `kube-system`, so every credential InfraEye hands out is visible, auditable, and revocable in one place — `kubectl delete ns read-only` revokes everything at once. Revoking an individual identity deletes its ServiceAccount, which invalidates every token ever issued for it, including unexpired ones.

**What the generated kubeconfig can do:**
- Read all resources in all namespaces, including Secrets & ConfigMaps, pod logs, nodes/PVs/CRDs/events

**What it cannot do:**
- Create, apply, deploy, edit, patch, scale, or delete anything
- `exec` or port-forward into pods

> Secret read access is cluster-wide by design (the generator does not use the built-in `view` ClusterRole, which excludes Secrets and cluster-scoped resources) — whoever holds the file can read every credential stored in the cluster. Treat it as sensitive and prefer a short expiry.

## Security auditing

- **Kernel Scanner** — CVE scanning against the running kernel version
- **Server Hardening** — hardening posture checks per Linux server
- **Cluster Security** — Kubernetes cluster security posture
- **Resource Security** — security review for cataloged resources (databases, HTTP services, etc.)

## Credential handling

Per-user LLM API keys (OpenRouter/DeepSeek/Claude/Gemini/Mistral, see [[AI Assistant]]) are tagged `json:"-"` on the `User` model — they never serialize through `GET /api/users` or the create/update handlers, which are reachable by both `admin` and `devops` roles. Only `PUT /api/auth/me` explicitly echoes a user's *own* keys back, which is the one place they're meant to be visible.

Cluster kubeconfigs are likewise never serialized into API responses. Git sync PATs are redacted from sync error messages before they reach logs or the UI.

## Resource gateway

Cataloged `Resource`s (databases, internal HTTP services, generic TCP) can be reached through an optional external gateway (`RESOURCE_GATEWAY_URL`/`RESOURCE_GATEWAY_TOKEN`) instead of exposing those ports directly on the InfraEye host.

See also: [[Architecture]] · [[AI Assistant]]

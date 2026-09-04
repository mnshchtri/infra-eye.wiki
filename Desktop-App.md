# Desktop App

A fully self-contained native build (Wails v2) — no Docker, no Postgres, no Redis. Backend, an embedded SQLite database, and the UI all run as a single local process. Intended for single-user local use, not the multi-user server deployments in [[Deployment]].

Built natively per-OS in CI (`.github/workflows/desktop-release.yml`) on every `desktop-v*` tag, since Wails' native webview layer (WebKit/WebKitGTK/WebView2) can't be cross-compiled from one machine.

## Install

**macOS (Apple Silicon)**:
```bash
brew tap mnshchtri/infra-eye
brew install --cask infra-eye
```
Tap source: [homebrew-infra-eye](https://github.com/mnshchtri/homebrew-infra-eye). The cask clears the quarantine flag on install, working around the app being ad-hoc signed rather than notarized with an Apple Developer ID — without that, Gatekeeper reports the app as "damaged." A `.dmg` downloaded directly from Releases doesn't get this treatment and needs the same manual `xattr` step.

**Linux (Arch/Omarchy)**:
```bash
curl -LO https://github.com/mnshchtri/infra-eye/releases/latest/download/InfraEye-Linux.pkg.tar.zst
sudo pacman -U InfraEye-Linux.pkg.tar.zst
```
An AUR package (`infraeye-bin`) exists in `packaging/aur/` but isn't published yet — AUR registration has been closed platform-wide (anti-abuse measure) as of this writing.

**Linux (Debian/Ubuntu)**:
```bash
curl -LO https://github.com/mnshchtri/infra-eye/releases/latest/download/InfraEye-Linux.deb
sudo dpkg -i InfraEye-Linux.deb
```

**Windows**: download `InfraEye-Windows-amd64.exe` from [Releases](https://github.com/mnshchtri/infra-eye/releases).

Both Linux packages ship the same binary — the `.pkg.tar.zst` is built via `makepkg` in an Arch container as a repackage of the `.deb`, since only one Linux CI job builds the app itself.

## Self-update

The in-app "Check for Updates" button compares the running version against the latest `desktop-v*` GitHub release and, on Linux, picks the right package format and installer automatically:

- **pacman-based systems** (Arch/Omarchy): downloads `InfraEye-Linux.pkg.tar.zst`, installs via `pkexec pacman -U --noconfirm`
- **dpkg-based systems**: downloads `InfraEye-Linux.deb`, installs via `pkexec dpkg -i`

(`backend/internal/updater/`) — `pkexec` shows the OS's native polkit auth dialog, since installing a system package needs root and this is the standard GUI-friendly way to ask for it.

## Build from source

```bash
go install github.com/wailsapp/wails/v2/cmd/wails@latest
git clone https://github.com/mnshchtri/infra-eye && cd infra-eye
make desktop-build
```

This builds the frontend with `VITE_API_URL` pointed at the desktop backend's fixed local port (`127.0.0.1:8073`), copies the output into `backend/cmd/desktop/frontenddist`, and runs `wails build`. Output lands in `backend/cmd/desktop/build/bin/`.

Linux builds additionally need `libgtk-3-dev` and `libwebkit2gtk-4.1-dev` (or `4.0-dev` on older distros).

## Cutting a release

Version is tracked in `frontend/package.json` — bump it, run `make desktop-stamp-version` to sync `backend/cmd/desktop/wails.json`'s `productVersion`, commit, then tag `desktop-v<version>` and push the tag to trigger the build workflow.

## App data locations

| OS | Directory |
|---|---|
| macOS | `~/Library/Application Support/InfraEye` |
| Linux | `~/.config/InfraEye` (or `$XDG_CONFIG_HOME/InfraEye`) |

Holds `infraeye.db` (SQLite, WAL mode), a generated `jwt.secret` (persisted across restarts), and `mcp/kubeconfig` (only when the MCP sidecar is running).

## Troubleshooting

**Kubernetes cluster shows "offline" / no data** — the Kubernetes Explorer connects directly via `client-go` using that server's stored kubeconfig; it doesn't go through the MCP sidecar. This is almost always a real network path problem, not an InfraEye bug. Check `GET /api/servers` for `status`/`k8s_connected`, test raw reachability (`curl -sk https://<host>:6443/version`), and if the cluster runs in a local VM, try restarting the VM — private networking can go stale after sleep/wake or a VPN toggle.

**MCP sidecar issues** — `kubernetes-mcp-server` is auto-spawned only if found on `PATH`; if missing, cluster management degrades gracefully (SSH/Linux-server monitoring is unaffected). `GET /api/mcp/status` returning `available: true` only proves *something* answers on `127.0.0.1:8090` — check `ps aux | grep kubernetes-mcp-server` or the `mcp-server.log` in the app-data directory to confirm for real.

See also: [[Architecture]] · [[Deployment]]

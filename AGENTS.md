# AGENTS.md — Sentinel

Lightweight HTTP & TLS health checker with Prometheus metrics. Written in Go, deployed to Kubernetes.

## Commands

```bash
go build -o sentinel .                    # Build binary
go vet ./...                               # Lint (used in CI)
go build ./...                             # Compile check (used in CI)
./sentinel                                 # Run with static config (config.yaml)
./sentinel --discover                      # Run with K8s ingress auto-discovery
./sentinel -config /path/to/config.yaml    # Run with custom config path
```

There are no unit tests in this project. CI only runs `go vet` and `go build`.

## Architecture

```
main.go              → Entry point: flag parsing, config loading, starts metrics server, checker, and optionally the ingress watcher
internal/config/     → Config loading from YAML; Target struct (URL + Host) used throughout
internal/checker/    → Core health-check loop: HTTP reachability, TLS redirect, certificate validity
internal/discovery/  → K8s Ingress watcher using client-go informers; pushes targets to checker
internal/metrics/    → Prometheus metric definitions (all registered via promauto)
```

**Control flow:**
1. `main.go` loads config, starts an HTTP server (`/metrics` + `/healthz`)
2. `checker.Run()` loops on a ticker, checking all targets concurrently with `sync.WaitGroup`
3. When `--discover` is set, `discovery.New()` starts a K8s informer that watches all Ingress resources cluster-wide. On any add/update/delete, it rebuilds the target list and calls `checker.UpdateTargets()` via a callback
4. Checker reads targets under `sync.RWMutex`; discovery writes targets under the same lock

**Key design decisions:**
- Config uses dual fields (`RawInterval`/`Interval`, `RawTargets`/`Targets`) because `time.Duration` doesn't implement `yaml.Unmarshaler` — durations are parsed as strings then converted
- `recordUp`/`recordDown` status boundary: **2xx–4xx = up**, 5xx+ = down. A 404 is considered "up" (reachable)
- The no-redirect client (`CheckRedirect` returns `http.ErrUseLastResponse`) is used specifically for TLS redirect checks against `http://<host>/`
- `DisableKeepAlives: true` on the transport ensures fresh connections per check
- Discovery mode ignores the config file entirely if `--discover` is set (config load failure is non-fatal in that path)
- If `Load()` returns nil config (e.g., empty file), `Default()` is used as fallback

## K8s Deployment

- Manifests in `k8s/` — deployed via `kubectl apply -k k8s/` (kustomize)
- Runs as non-root (UID 1001) with `--discover` flag
- Service has Prometheus scrape annotations
- Image tag in `k8s/kustomization.yaml` is auto-bumped by CI on push to main (patch version auto-increment)
- Requires a `ClusterRole` + `ClusterRoleBinding` for ingress read access (not in repo — see README for RBAC manifest)
- `imagePullSecrets: registry-credentials` must exist in the `apps` namespace

## CI/CD

Two workflows:
- **`.github/workflows/test.yml`** — runs `go vet` + `go build` on PRs to main
- **`.github/workflows/build-and-deploy.yml`** — on push to main: runs vet/build, builds Docker image, auto-tags next patch version, pushes to registry, updates kustomization image tag, deploys to cluster. Has ntfy failure notification.

Secrets used: `REGISTRY_URL`, `REGISTRY_USERNAME`, `REGISTRY_PASSWORD`, `KUBECONFIG`, `NTFY_URL`, `NTFY_PASSWORD`

Commits with `[skip ci]` in the message bypass the build-and-deploy workflow (used by the auto-tag commit).

## Gotchas

- **No test suite**: there are no `*_test.go` files. Adding tests requires bootstrapping the test infrastructure
- **Discovery is in-cluster only**: `discovery.New()` calls `rest.InClusterConfig()` — it will fail outside a K8s pod. For local development, use static config mode (no `--discover` flag)
- **All ingresses, all namespaces**: the informer uses `NewSharedInformerFactory` with no namespace filter. It watches every ingress in the cluster
- **Dockerfile doesn't create UID 1001 user**: the K8s manifest sets `runAsUser: 1001` but the Alpine-based image doesn't explicitly create that user. This works because the binary doesn't need a home directory, but it means `whoami` inside the container will show a numeric UID
- **TLS check hardcodes port 443**: `checkCertificate` always dials `<host>:443` regardless of the target URL's port
- **Config path flag is `-config`** (single dash), not `--config`. Go's `flag` package allows both forms, but the convention in this codebase is single-dash
- **`promauto` registers metrics globally**: all metrics in `internal/metrics/` are auto-registered on import. There's no explicit registry — you can't easily isolate them for testing

# petclinic-gitops-repo

A GitOps repository for deploying the Spring PetClinic microservices application on AKS using ArgoCD, Helm, Traefik Gateway API, and the kube-prometheus-stack.

---

## Repository Structure

```
petclinic-gitops-repo/
├── apps/
│   └── petclinic/
│       ├── Chart.yaml          # Umbrella Helm chart (wraps spring-petclinic from ACR)
│       └── values-dev.yaml     # Dev environment image tag overrides
├── bootstrap/
│   ├── argo-cd-route.yaml      # HTTPRoute exposing ArgoCD UI
│   ├── main-gateway.yaml       # Traefik Gateway + RBAC
│   └── platform-apps-root.yaml # Root App-of-Apps pointing at platform/
├── cluster-routes/
│   └── prometheus-route.yaml   # HTTPRoute exposing Prometheus UI
└── platform/
    ├── argocd-app.yaml          # ArgoCD self-managed install
    ├── cert-manager-app.yaml    # cert-manager install
    ├── external-secrets-app.yaml
    ├── monitoring-routes-app.yaml
    ├── petclinic-app.yaml       # PetClinic dev application
    ├── prometheus-app.yaml      # kube-prometheus-stack install
    └── traefik-app.yaml         # Traefik ingress controller
```

---

## How It Works

### App-of-Apps Pattern

The entry point is `bootstrap/platform-apps-root.yaml` — a single ArgoCD `Application` that watches the `platform/` directory. Every YAML file in `platform/` is itself an ArgoCD `Application`, so adding a new platform tool is as simple as dropping a file there and pushing to `main`.

```
bootstrap/platform-apps-root.yaml
    └── watches platform/
            ├── argocd-app.yaml
            ├── cert-manager-app.yaml
            ├── external-secrets-app.yaml
            ├── monitoring-routes-app.yaml
            ├── petclinic-app.yaml
            ├── prometheus-app.yaml
            └── traefik-app.yaml
```

### Umbrella Helm Chart (PetClinic)

`apps/petclinic/` is a thin wrapper Helm chart. It has no templates of its own — its sole job is to declare `spring-petclinic` as a dependency pulled from Azure Container Registry:

```yaml
dependencies:
  - name: spring-petclinic
    version: "0.1.0"
    repository: "oci://myregistry20260602.azurecr.io/helm"
```

ArgoCD detects `Chart.yaml`, triggers the Helm engine, and passes `values-dev.yaml` to inject per-environment image tags. CI pipelines update image tags in `values-dev.yaml` and push to `main`; ArgoCD polls every 3 minutes and rolls out the change automatically.

### Gateway API Routing

All external traffic flows through a single Traefik `Gateway` (`main-gateway`, port 8000) in the `default` namespace. Individual services claim a hostname by creating an `HTTPRoute` that references this gateway — no need to touch the gateway itself.

| Hostname | Service | Namespace |
|---|---|---|
| `argo.aks.com` | `argocd-server:80` | `argocd` |
| `prometheus.aks.com` | `prometheus-stack-kube-prom-prometheus:9090` | `monitoring` |

---

## Platform Components

| App | Chart / Source | Version | Namespace |
|---|---|---|---|
| ArgoCD (self-managed) | `argoproj/argo-helm` | 6.7.11 | `argocd` |
| cert-manager | `jetstack/cert-manager` | v1.14.5 | `cert-manager` |
| External Secrets | `external-secrets/external-secrets` | 0.9.18 | `external-secrets` |
| Traefik | `traefik/traefik` | 33.0.0 | `traefik` |
| kube-prometheus-stack | `prometheus-community/kube-prometheus-stack` | 58.2.2 | `monitoring` |
| PetClinic | ACR OCI (`spring-petclinic 0.1.0`) | per tag | `dev` |

---

## Sync Policy

All ArgoCD Applications are configured with:

```yaml
syncPolicy:
  automated:
    prune: true      # removes resources deleted from Git
    selfHeal: true   # reverts manual kubectl changes back to Git state
```

`petclinic-app` additionally creates the `dev` namespace if it doesn't exist (`CreateNamespace=true`). `prometheus-app` uses `ServerSideApply=true` to handle the large Prometheus CRDs safely.

---

## Deploying from Scratch

1. Install ArgoCD into the cluster and apply the bootstrap files manually once:

   ```bash
   kubectl apply -f bootstrap/main-gateway.yaml
   kubectl apply -f bootstrap/argo-cd-route.yaml
   kubectl apply -f bootstrap/platform-apps-root.yaml
   ```

2. ArgoCD picks up `platform-apps-root.yaml`, discovers everything under `platform/`, and self-installs all platform components.

3. Push image tag updates to `values-dev.yaml` via CI — ArgoCD deploys the new version automatically.

---

## CI Integration

The CI pipeline (GitHub Actions) builds each microservice image, tags it with the short commit SHA, and updates the matching `imageTag` field in `apps/petclinic/values-dev.yaml`:

```yaml
spring-petclinic:
  global:
    imageTag: "<commit-sha>"   # fallback for all services
  services:
    config-server:
      imageTag: "<commit-sha>"
    api-gateway:
      imageTag: "<commit-sha>"
    # ... etc
```

ArgoCD detects the commit, runs `helm dependency update` against ACR, and syncs the new pods into the `dev` namespace.

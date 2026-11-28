# argocd-salaserver

GitOps repository for the **salaserver** Kubernetes cluster. [Argo CD](https://argo-cd.readthedocs.io/) watches this repo and keeps the cluster in sync with what is declared here: Helm charts (wrapper charts with upstream dependencies) and plain Kubernetes manifests.

> Architecture diagram: [infra-schema.html](https://htmlpreview.github.io/?https://github.com/fsklenar/argocd-salaserver/blob/main/infra-schema.html)

## Table of contents

- [How it works](#how-it-works)
- [Repository structure](#repository-structure)
- [Applications](#applications)
- [Getting started](#getting-started)
- [Adding a new application](#adding-a-new-application)
- [Secrets management](#secrets-management)
- [Policies and security](#policies-and-security)
- [Backup and restore](#backup-and-restore)
- [Scripts](#scripts)
- [License](#license)

## How it works

The repo uses the **app-of-apps pattern with ApplicationSets**:

1. `argocd/application.yaml` makes Argo CD manage its own configuration from `argocd/manifests/`.
2. `argocd/applicationset.yaml` uses a **Git directory generator**: every folder in `applications/*` automatically becomes an Argo CD Application named after the folder and deployed into a namespace with the same name.
3. `argocd/applicationset-gitlabrunner.yaml` does the same for `applications/gitlab-runner/*`, creating one `gitlab-runner-<name>` Application per subfolder (all deployed into the `gitlab-runner` namespace, `create-only` sync policy).

Namespace overrides (via `templatePatch`):

| Application | Target namespace |
|-------------|------------------|
| `grafana-operator` | `monitoring` |
| `cilium` | `kube-system` |
| everything else | same as folder name |

All applications belong to the Argo CD project `salaserver` and use `ServerSideApply=true`.

## Repository structure

```
.
├── argocd/
│   ├── application.yaml                  # Argo CD self-management
│   ├── applicationset.yaml               # generates an app per applications/* folder
│   ├── applicationset-gitlabrunner.yaml  # generates an app per gitlab-runner/* folder
│   └── manifests/                        # Argo CD install, ingress, HTTPRoute, ServiceMonitor, cmd-params
├── applications/                         # one folder = one deployed application
│   ├── <app>/Chart.yaml + values.yaml    # Helm-based app (upstream chart as dependency)
│   ├── <app>/templates/                  # extra manifests (namespace, ExternalSecret, HTTPRoute, NetworkPolicy, ...)
│   └── <app>/*.yaml                      # plain-manifest app
├── scripts/
│   └── label_namespace.sh                # helper to re-trigger namespace labelling
├── infra-schema.html                     # infrastructure architecture diagram
└── LICENSE                               # GPL-3.0
```

## Applications

### Helm-based (wrapper chart + upstream dependency)

| Application | Upstream chart | Purpose |
|-------------|----------------|---------|
| `cilium` | cilium | CNI / networking |
| `cert-manager` | cert-manager (Jetstack) | TLS certificates, ClusterIssuer |
| `external-secrets` | external-secrets | Secrets sync from external store |
| `kyverno` | kyverno | Policy engine |
| `kyverno-policies` | kyverno-policies | Standard policy set |
| `monitoring` | kube-prometheus-stack | Prometheus, Alertmanager, Grafana |
| `grafana-operator` | grafana-operator | Grafana resources (deployed to `monitoring`) |
| `velero` | velero | Cluster backup |
| `cnpg-system` | cloudnative-pg | PostgreSQL operator |
| `elastic-system` | eck-operator | Elasticsearch / Kibana / Fluentd |
| `headlamp` | headlamp | Kubernetes web UI |
| `gitlab` | garage + custom templates | GitLab with PostgreSQL and Redis |
| `nexus` | nxrm-ha | Sonatype Nexus Repository |
| `immich` | immich (OCI) | Photo management |

### Plain manifests

| Application | Purpose |
|-------------|---------|
| `metrics-server` | Resource metrics API |
| `local-path-storage` | Local PV provisioner |
| `vpa` | Vertical Pod Autoscaler |
| `prometheus-components` | Extra dashboards (ConfigMaps), alerts, PV |
| `kyverno-custom-policies` | Custom policies (disallow `latest` tag, disallow `default` namespace) |
| `gitlab-runner` | GitLab runners (one subfolder per runner) |
| `it-tools` | IT tools web app |
| `wordpress-dev` | WordPress + MySQL (dev) |
| `webapp-dev` | Sample web app (dev) |
| `ai-agent` | AI agent workloads (LiteLLM, RBAC, ExternalSecret) |

## Getting started

### Prerequisites

- A running Kubernetes cluster
- `kubectl` with cluster-admin access
- [Cilium](https://docs.cilium.io/en/stable/gettingstarted/k8s-install-default/) as the CNI (also managed here via `applications/cilium`)
- Optional: `argocd` CLI

### 1. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/master/manifests/install.yaml
```

### 2. Bootstrap from this repository

Create the `salaserver` Argo CD project, then apply the root resources:

```bash
kubectl apply -n argocd -f argocd/application.yaml
kubectl apply -n argocd -f argocd/applicationset.yaml
kubectl apply -n argocd -f argocd/applicationset-gitlabrunner.yaml
```

Argo CD will then discover every folder under `applications/` and sync it.

### 3. Access the UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
argocd admin initial-password -n argocd
```

Argo CD can also be exposed through `argocd/manifests/ingress.yaml` or `httproute.yaml` (Gateway API).

## Adding a new application

1. Create `applications/<app-name>/`.
2. Pick one:
   - **Helm:** add a `Chart.yaml` that declares the upstream chart as a dependency, plus `values.yaml`:
     ```yaml
     apiVersion: v2
     name: my-app
     type: application
     version: 1.0.0
     dependencies:
       - name: my-app
         version: 1.2.3
         repository: https://charts.example.com
     ```
   - **Manifests:** drop plain YAML files into the folder.
3. Add a `templates/namespace.yaml` if the namespace needs labels or special settings.
4. Commit and push to `main`. The ApplicationSet creates the Application automatically.

If the app must deploy to a different namespace than its folder name, add a branch to `templatePatch` in `argocd/applicationset.yaml`.

## Secrets management

Secrets are **not** stored in Git. Applications use [External Secrets Operator](https://external-secrets.io/) with a `ClusterSecretStore` (`gcp-secret-manager-store`) and `ExternalSecret` resources in each app's `templates/` (e.g. cert-manager's Cloudflare API token).

## Policies and security

- **Kyverno** enforces cluster policies, including custom rules in `applications/kyverno-custom-policies/`:
  - `disallow-latest-tag`
  - `disallow-default-namespace`
- Archived NetworkPolicy examples (default deny, namespace ingress/egress, internet egress block) are in `applications/kyverno-custom-policies/archive/`.
- Several apps ship their own `NetworkPolicy` (`netpol.yaml`).
- **VPA** configs are provided for selected workloads.

## Backup and restore

Velero is configured in `applications/velero/`. Useful commands:

```bash
velero backup get
velero backup create <name>
velero schedule create <name>-schedule --schedule="0 3 * * *"
velero backup describe <name>
velero backup logs <name>
velero backup delete <name>
```

## Scripts

| Script | Description |
|--------|-------------|
| `scripts/label_namespace.sh` | Adds then removes a temporary label on every namespace (forces watchers such as Kyverno/Cilium to re-evaluate them). |

## License

Licensed under the [GNU General Public License v3.0](LICENSE).

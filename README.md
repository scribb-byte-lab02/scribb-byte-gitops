# gitops

The desired state of the Kubernetes clusters: what runs where, at which image version.
Argo CD watches this repo and makes each cluster match it.

- Humans change it through pull requests.
- The app's CI changes it by committing new image tags.
- Rolling back is a `git revert`.

## Layout

```
platform/gateway/
├── base/
│   ├── gatewayclass.yaml   "alb": handled by the AWS Load Balancer Controller
│   └── gateway.yaml        the one shared Gateway → one internet-facing ALB per cluster
└── overlays/{qa,prod}/     per-environment Gateway settings (e.g. HTTPS certificate)
platform/monitoring/        settings for the kube-prometheus-stack chart (Prometheus + Grafana)
├── values.yaml             every cluster
└── values-qa.yaml          QA: no disk, 3 days of history
apps/demo-app/
├── base/                   what demo-app looks like everywhere
│   ├── deployment.yaml     pods: probes, security settings, spread across AZs
│   ├── service.yaml        stable in-cluster address for the pods
│   ├── httproute.yaml      attaches demo-app to the shared Gateway
│   └── targetgroupconfig.yaml  how the ALB health-checks the pods
└── overlays/
    ├── qa/                 2 replicas, APP_ENV=qa,   image tag set by CI on every build
    └── prod/               3 replicas, APP_ENV=prod, image tag set by CI on release
argocd/
├── qa/                     Argo CD Applications for the QA cluster:   gateway.yaml, demo-app.yaml, monitoring.yaml
└── prod/                   Argo CD Applications for the prod cluster: gateway.yaml, demo-app.yaml
```

Each cluster runs **its own Argo CD**, which watches only its own overlay. QA and prod
stay fully separate: neither cluster needs credentials for the other account.

## How an image gets deployed

Each overlay has an `images:` entry named `app`. CI rewrites its `newName` and
`newTag`, then commits:

```yaml
images:
  - name: app
    newName: <account>.dkr.ecr.us-east-1.amazonaws.com/demo-app
    newTag: <git sha or release version>
```

Argo CD notices the commit and rolls out the new image.

## Preview locally

```sh
kubectl kustomize apps/demo-app/overlays/qa
```

## Prerequisites in each cluster

`terraform/platform` in the infra repo installs everything this repo needs:

1. Argo CD, and a "root" Application that applies every file in `argocd/<env>/`
2. The AWS Load Balancer Controller and the Gateway API CRDs (as an Argo CD Application)

One thing is created by hand, because a password doesn't belong in git: Grafana's admin
Secret. Until it exists, the Grafana pod waits with `CreateContainerConfigError`.

```sh
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$(openssl rand -base64 24)"
```

Argo CD leaves the Secret alone: it isn't in this repo, so Argo CD doesn't track it.

## Adding an app

1. Add its manifests under `apps/<app>/`, with an `HTTPRoute` whose `parentRefs` points at
   the `public` Gateway in the `gateway` namespace. Give it a hostname (or path prefix),
   since the Gateway is shared.
2. Add its Application file to `argocd/<env>/`.

The new route appears on the existing ALB: no new load balancer, no Terraform change.

## Monitoring (QA only for now)

Prometheus collects metrics from the nodes, pods and Kubernetes itself. Grafana shows them,
with dashboards already built in (Dashboards → Kubernetes / Compute Resources / …).

**Grafana** is on the shared ALB at `/grafana/`, user `admin`:

```sh
kubectl -n gateway get gateway public   # ADDRESS → http://<address>/grafana/
kubectl -n monitoring get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

Until there's HTTPS (Phase 7), the login crosses the internet unencrypted: keep the
generated password, and don't reuse it anywhere.

**Prometheus** has no login at all, so it stays off the ALB. Open it through a port-forward:

```sh
# → http://localhost:9090 (Status → Target health shows what it scrapes)
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090
```

To have an app's metrics collected, add a `ServiceMonitor` (or `PodMonitor`) next to its
manifests in `apps/<app>/`. Prometheus reads them from every namespace.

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
├── qa/                     Argo CD Applications for the QA cluster:   gateway.yaml, demo-app.yaml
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

`terraform/platform` in the infra repo installs everything this repo needs, so nothing
here is applied by hand:

1. Argo CD, and a "root" Application that applies every file in `argocd/<env>/`
2. The AWS Load Balancer Controller and the Gateway API CRDs (as an Argo CD Application)

## Adding an app

1. Add its manifests under `apps/<app>/`, with an `HTTPRoute` whose `parentRefs` points at
   the `public` Gateway in the `gateway` namespace. Give it a hostname (or path prefix),
   since the Gateway is shared.
2. Add its Application file to `argocd/<env>/`.

The new route appears on the existing ALB: no new load balancer, no Terraform change.

# gitops

The desired state of the Kubernetes clusters: what runs where, at which image version.
Argo CD watches this repo and makes each cluster match it.

- Humans change it through pull requests.
- The app's CI changes it by committing new image tags.
- Rolling back is a `git revert`.

## Layout

```
apps/demo-app/
├── base/                  what demo-app looks like everywhere
│   ├── deployment.yaml    pods: probes, security settings, spread across AZs
│   ├── service.yaml       stable in-cluster address for the pods
│   └── ingress.yaml       → AWS Load Balancer Controller creates an internet-facing ALB
└── overlays/
    ├── qa/                2 replicas, APP_ENV=qa,   image tag set by CI on every build
    └── prod/              3 replicas, APP_ENV=prod, image tag set by CI on release
argocd/
├── qa/demo-app.yaml       Argo CD Application for the QA cluster  → overlays/qa
└── prod/demo-app.yaml     Argo CD Application for the prod cluster → overlays/prod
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

1. The AWS Load Balancer Controller, which provides the `alb` IngressClass
2. Argo CD and a "root" Application watching `argocd/<env>/`. Both are installed by
   `terraform/platform` in the infra repo, so nothing here is applied by hand.

To add an app to an environment, add its Application file to `argocd/<env>/`.

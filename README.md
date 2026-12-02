# fileshare-gitops

English | [Polski](README.pl.md)

Kubernetes manifests for fileshare-app. The cluster syncs with this repository through
ArgoCD, so changes are deployed with a commit, not with `kubectl apply`.

## Contents

| File | What it creates |
|---|---|
| `apps/fileshare.yaml` | The ArgoCD application `fileshare`, which deploys `k8s/` to the `fileshare` namespace |
| `k8s/kustomization.yaml` | The list of manifests, the namespace and the image tags |
| `k8s/namespace.yaml` | The `fileshare` namespace |
| `k8s/backend-sa.yaml` | The `backend` ServiceAccount with an IAM role (IRSA) for the bucket |
| `k8s/config.yaml` | Backend ConfigMap: bucket, region, Valkey address, file size limit |
| `k8s/backend.yaml` | Backend Deployment, Service and HPA (2–5 pods, CPU 70%) |
| `k8s/frontend.yaml` | Frontend Deployment (2 pods) and Service |
| `k8s/valkey.yaml` | Valkey Deployment (1 pod) and Service, with the password from a Secret |
| `k8s/ingress.yaml` | Ingress: `/api` to the backend, `/` to the frontend |

## How it works

The root app from fileshare-infra reads the `apps/` directory and creates the `fileshare` application.
That application keeps the `fileshare` namespace in line with `k8s/` on the `main` branch. With `prune`
it removes resources deleted from the repository, and with `selfHeal` it reverts manual changes in the cluster.

A new version of the app reaches the cluster like this:

1. A push to fileshare-app triggers CI, which builds images tagged with the commit SHA.
2. CI changes `newTag` in `k8s/kustomization.yaml` (`kustomize edit set image`) and commits
   here. The Deployments only have a name in `image` (`backend`, `frontend`), and Kustomize replaces
   it with the full image and tag.
3. ArgoCD sees the new commit (it checks about every 3 minutes) and does a rolling update.

An Ingress with `ingressClassName: alb` is handled by the AWS Load Balancer Controller, which creates
a public ALB for it. `target-type: ip` means the ALB sends traffic straight to the pods, not through
the nodes. The ALB health check for the backend goes to `/healthz` (an annotation on the Service),
because `/` on the backend returns 404.

The backend has two probes. Liveness on `/healthz` restarts a hung process. Readiness on
`/ready` takes the pod out of traffic when there's no connection to Valkey. The HPA uses metrics-server
installed by fileshare-infra and measures CPU usage against `requests`, which is why every container
has `requests` and a memory limit set.

## Design decisions

- **Valkey without a persistent volume.** The metadata expires anyway, and a disk would need the EBS CSI
  driver and a StatefulSet. The tradeoff is that restarting the Valkey pod invalidates all active links.
- **Backend without `replicas`.** The HPA controls the number of pods. If `replicas` were in the manifest,
  ArgoCD (`selfHeal`) would revert every change made by the HPA.
- **Valkey password outside the repository.** The repository is public, so the Secret is created by hand.
- **HTTP instead of HTTPS.** An ACM certificate requires your own domain. Files still go to S3 over HTTPS,
  but links from the API go over HTTP. For production: a domain, an ACM certificate and the
  `listen-ports` and `ssl-redirect` annotations on the Ingress.

## After every `tofu apply`

Once ArgoCD creates the namespace, you need to create the Secret with the Valkey password. Until then,
the backend and Valkey pods wait in `CreateContainerConfigError`.

```sh
kubectl -n fileshare create secret generic valkey --from-literal=password=$(openssl rand -hex 16)
```

## Checking

```sh
kubectl kustomize k8s                        # preview of what goes to the cluster
kubectl -n argocd get applications           # root and fileshare: Synced, Healthy
kubectl -n fileshare get pods,hpa,ingress    # ALB address in the ADDRESS column
```

Before `tofu destroy`, delete the root app first so the LB controller has time to remove the ALB.
The exact steps are in the fileshare-infra README.

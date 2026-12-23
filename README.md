# Argo CD sample applications

This repository contains Argo CD `Application` definitions under `apps/` and
the Kubernetes workload manifests they deploy under `manifests/`. The sample
Applications target the `tenant-a` and `tenant-b` vClusters registered in the
`multi-tenant-vcluster-with-argocd` Kind demo.

## Included applications

- `apps/hello-world.yaml` deploys the HTTP echo service from
  `manifests/hello-world/` to namespace `tenant-a` in the `tenant-a` vCluster.
- `apps/nginx.yaml` deploys NGINX from `manifests/nginx/` to namespace
  `tenant-b` in the `tenant-b` vCluster.

## Deploy with the Kind demo

The demo bootstrap installs Argo CD, registers both vClusters, and creates a
parent Application that watches the `apps/` directory. It applies the child
Application definitions to Argo CD; each child then syncs its workload
manifests to its tenant cluster. The repository is public and is accessed over
HTTPS:

```text
https://github.com/jmazumder/argo-cd-apps.git
```

From the `multi-tenant-vcluster-with-argocd` repository, start the demo with:

```sh
./scripts/bootstrap.sh
```

Check sync and workload status:

```sh
kubectl --kubeconfig .kind-kubeconfig -n argocd get applications
vcluster connect tenant-a -n tenant-a -- \
  kubectl get deployments,services -n tenant-a
vcluster connect tenant-b -n tenant-b -- \
  kubectl get deployments,services -n tenant-b
```

To access the HTTP echo service locally:

```sh
vcluster connect tenant-a -n tenant-a -- \
  kubectl port-forward -n tenant-a svc/hello-world 8080:80
curl http://localhost:8080
```

Change an Application definition under `apps/` or a workload manifest under
`manifests/` and push it to `main`; Argo CD automatically syncs the change.
The two Applications currently target one tenant each. To deploy each app to
multiple tenants, use an ApplicationSet generator or Kustomize overlays to
produce per-tenant Application definitions with the appropriate destination,
namespace, and AppProject.
# argo-cd-apps

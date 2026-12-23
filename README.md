# Argo CD sample applications

This repository contains Argo CD `ApplicationSet` definitions under `apps/`
and the Kubernetes workload manifests they deploy under `manifests/`. The
ApplicationSets create both sample apps in every tenant vCluster registered
with the `tenant: "true"` cluster label.

## Included applications

- `apps/hello-world.yaml` creates a Hello World Application in the
  `hello-world` namespace of every tenant cluster.
- `apps/nginx.yaml` creates an NGINX Application in the `nginx` namespace of
  every tenant cluster.

## Deploy with the Kind demo

The demo bootstrap installs Argo CD, registers both vClusters with the tenant
label, and creates a parent Application that watches the `apps/` directory.
The ApplicationSets then create one Application per app per tenant. The repo
is public and is accessed over HTTPS:

```text
https://github.com/jmazumder/argo-cd-apps.git
```

From the `multi-tenant-vcluster-with-argocd` repository, start the demo with:

```sh
./scripts/bootstrap.sh
```

Check sync and workload status:

```sh
kubectl --kubeconfig .kind-kubeconfig -n argocd get applications,applicationsets
vcluster connect tenant-a -n tenant-a -- \
  kubectl get deployments,services -n hello-world,nginx
vcluster connect tenant-b -n tenant-b -- \
  kubectl get deployments,services -n hello-world,nginx
```

To access the HTTP echo service locally:

```sh
vcluster connect tenant-a -n tenant-a -- \
  kubectl port-forward -n hello-world svc/hello-world 8080:80
curl http://localhost:8080
```

Change an ApplicationSet definition under `apps/` or a workload manifest
under `manifests/` and push it to `main`; Argo CD automatically syncs the
change. To add another tenant to the Kind demo, run
`./scripts/create-tenant.sh <tenant-name>` in the
`multi-tenant-vcluster-with-argocd` repository. The script creates the
vCluster, registers it with the tenant label, and creates its scoped AppProject;
the ApplicationSets then deploy both apps automatically.
# argo-cd-apps

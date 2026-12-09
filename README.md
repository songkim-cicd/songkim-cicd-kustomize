# songkim-cicd-kustomize

Kustomize manifests to install **songkim-cicd** on a Kubernetes cluster (one cluster: the one cicd runs in is the one it deploys to).

```
base/            Namespace, ServiceAccount, RBAC, ConfigMap, Service (ClusterIP), NetworkPolicy, StatefulSet
overlays/prod/   image, token (secretGenerator), fixed clusterIP, node CIDR
```

## Install

```sh
cd overlays/prod
cp cicd.env.example cicd.env          # CICD_TOKEN=<long random string>, never committed
# edit kustomization.yaml: images (where you pushed songkim-cicd), clusterIP, node CIDR
kubectl apply -k .
kubectl -n cicd port-forward svc/cicd 8080:8080
# http://localhost:8080  ·  first admin password:
kubectl -n cicd exec cicd-0 -- cat /data/initial-admin-password
```

## Things that must match

| Where | Value | Why |
|---|---|---|
| Service `clusterIP` (overlay patch) | e.g. `10.43.0.50` | nodes' containerd pull images from it; `*.svc` names don't resolve on nodes |
| ConfigMap `registry_host` (base/configmap.yaml) | same IP + `:8080` | image references cicd writes |
| NetworkPolicy `cidr` (overlay patch) | your node network | lets the nodes pull; must not cover the pod CIDR |

Every node must allow plain-HTTP pulls from `http://<clusterIP>:8080` (containerd `hosts.toml`, or k3s `registries.yaml`). See the songkim-cicd-core README.

Prefer Helm? The same install is in `songkim-cicd-helm`.

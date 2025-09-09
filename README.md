### Neo4j v5 three‑node cluster on local Kubernetes — learning journey

This guide walks through spinning up a 3‑server Neo4j Enterprise cluster locally with Kubernetes (Kind or Minikube), then basic operations, troubleshooting, and break & recovery drills.

---

## Prerequisites

- kubectl v1.26+
- Helm v3.10+
- One local K8S option:
  - Kind: `kind create cluster --name neo4j-lab`
  - Minikube: `minikube start`
- A default dynamic StorageClass:
  - Kind: install local-path provisioner and set as default

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
kubectl get storageclass
```

Minikube usually has a default StorageClass out of the box (`standard`).

---

## Files in this repo

- `k8s/s.values.yaml`: baseline values for 3 single-replica releases joining the same cluster name. Defaults to `local-path` StorageClass.
- `k8s/sc-wffc.yaml`: StorageClass `csi-hostpath-wffc` using HostPath CSI with `WaitForFirstConsumer`.

---

## Deploy the 3-node cluster

1) Create namespace and add Helm repo

```bash
kubectl create namespace neo4j || true
helm repo add neo4j https://helm.neo4j.com/neo4j
helm repo update
```

2) Create the StorageClass referenced by values

Apply the StorageClass before installing releases so PVCs can bind:

```bash
kubectl apply -f /Users/klausmueller/Documents/neo4j/k8s/sc-wffc.yaml
kubectl get sc csi-hostpath-wffc -o yaml | egrep 'provisioner:|volumeBindingMode:'
# expect:
# provisioner: hostpath.csi.k8s.io
# volumeBindingMode: WaitForFirstConsumer
```

Notes:
- Minikube: ensure the driver is enabled: `minikube addons enable csi-hostpath-driver`.

3) Adjust storage class if needed

- If your default StorageClass is not `local-path`, either:
  - Edit `k8s/s.values.yaml` and set `volumes.data.dynamic.storageClassName` to your class (e.g. `standard`), or
  - Override at install time with `--set volumes.data.dynamic.storageClassName=standard`.

4) Install three releases (lab-0, lab-1, lab-2)

```bash
for i in 0 1 2; do \
  helm install lab-$i neo4j/neo4j -n neo4j \
    -f /Users/klausmueller/Documents/neo4j/k8s/s.values.yaml; \
done
kubectl -n neo4j get pods -w
```

Wait until all three pods are `1/1 Running`.

---

## Access Neo4j

Port-forward one pod’s HTTP service:

```bash
kubectl -n neo4j port-forward svc/lab-0 7474:7474 7687:7687
```

Open `http://localhost:7474` and log in with the password from `k8s/s.values.yaml` (change it in values for real use). The three servers will form a cluster under the shared `neo4j.name`.

---

## Basic operations

- List services and endpoints:

```bash
kubectl -n neo4j get svc -o wide
kubectl -n neo4j get endpoints
```

- Check cluster membership from a pod shell:

```bash
kubectl -n neo4j exec -it pod/lab-0-0 -- bash -lc "cypher-shell -u neo4j -p '$NEO4J_AUTH' 'SHOW SERVERS'"
```

If `NEO4J_AUTH` is not exported in the pod, replace with the password you configured in the values file.

---

## Troubleshooting and logs

When a pod is `Pending`:

```bash
kubectl -n neo4j describe pod lab-1-0 | sed -n '/Events:/,$p'
kubectl -n neo4j get pvc
kubectl -n neo4j describe pvc -l app.kubernetes.io/instance=lab-1
kubectl get storageclass
```

Common causes:
- No default StorageClass or mismatched `storageClassName`
- Insufficient node resources (CPU/memory)

When a pod is `Running` but Neo4j is not ready:

```bash
kubectl -n neo4j logs pod/lab-0-0 --since=10m
kubectl -n neo4j logs pod/lab-0-0 -c neo4j --since=10m
kubectl -n neo4j describe pod lab-0-0 | sed -n '/Events:/,$p'
```

If the container restarts:

```bash
kubectl -n neo4j logs pod/lab-0-0 -c neo4j -p
```

Inspect StatefulSet and Services:

```bash
kubectl -n neo4j get statefulset,svc,pvc,pv
kubectl -n neo4j describe statefulset lab-0
```
Error when running *** helm install -n neo4j lab-0 neo4j/neo4j -f s.values.yaml ***

Error: INSTALLATION FAILED: cannot re-use a name that is still in use

```bash
helm ls -n neo4j
kubectl -n neo4j get statefulset
kubectl -n neo4j get pods
kubectl -n neo4j get pvc

kubectl -n neo4j get secret -l owner=helm -o name
kubectl -n neo4j delete $(kubectl -n neo4j get secret -l owner=helm,name=lab-0 -o name) 2>/dev/null || true

kubectl -n neo4j delete statefulset lab-0 lab-1 lab-2 --cascade=foreground 2>/dev/null || true
kubectl -n neo4j delete job --all 2>/dev/null || true

kubectl -n neo4j delete pvc --all --ignore-not-found
```

---

## Break & recovery drills

- Pod killover (expect automatic restart and leadership movement):

```bash
kubectl -n neo4j delete pod lab-0-0
```

- Simulate loss of quorum (delete two pods; cluster becomes read-only):

```bash
kubectl -n neo4j delete pod lab-1-0 lab-2-0
kubectl -n neo4j get pods -w
```

- Rebuild a member (dangerous: data loss on that member only):

```bash
kubectl -n neo4j delete pod lab-2-0
kubectl -n neo4j delete pvc -l app.kubernetes.io/instance=lab-2
# Then the pod will come back and resync from the cluster
```

---

## Cleanup

```bash
for i in 0 1 2; do \
  helm uninstall lab-$i -n neo4j || true; \
done
kubectl delete ns neo4j || true
```

---

## Next steps

- Move password into a Kubernetes Secret instead of inline values
- Tune memory and page cache for your node size
- Use a single multi-replica release instead of three single-replica releases (alternative topology)



# Mission 03 · Exercise 1: Deployment ownership

## Objective
Identify the owner chain for the `chefs` Deployment: **Deployment → ReplicaSet → Pods**, and distinguish ownership metadata from controller reconciliation.

## Prerequisites
- Local kind cluster `quest` and `kubectl` configured for it.
- Run from the `k8s-quest` repository root in PowerShell 5.1.
- Namespace: `default` (the namespace used in the original exercise).
- `missions/03-deployments/chefs.yaml` is the original Deployment manifest with `replicas: 3`, `app: chefs`, and container image `nginx:1.27`.
- **Do not apply the manifest if an existing `chefs` Deployment is being used for another exercise.** Inspect first. If you need a fresh run, use a disposable local lab and confirm the namespace/context.

## Situation
A Deployment declares three replicas. The question is: **Does it directly own the Pods, or does another Kubernetes object sit between them?**

## Task
Inspect the Deployment, its ReplicaSet, the three Pods, their owner references, labels, and rollout history. Do not manually scale or delete resources during this read-only investigation.

## Commands (PowerShell 5.1)

### 1. Confirm the target cluster and starting state
```powershell
kubectl config current-context
kubectl get deployment,replicaset,pods -n default -l app=chefs
```
The expected context for the original lab is `kind-quest`. Confirm it rather than assuming. If `chefs` is absent and you intentionally want to recreate the original exercise on your local lab, use:

```powershell
kubectl apply -n default -f missions/03-deployments/chefs.yaml
kubectl rollout status -n default deployment/chefs --timeout=120s
```
Do not treat the timeout as proof of failure or success by itself; inspect the resources and events if the rollout does not complete.

### 2. Inspect the ownership chain
```powershell
kubectl get deployment chefs -n default -o yaml
kubectl get replicasets -n default -l app=chefs -o yaml
kubectl get pods -n default -l app=chefs -o yaml
```
Find `metadata.ownerReferences` on the ReplicaSet and on each Pod. The Deployment itself had no owner in the reported run.

### 3. Inspect template identity and revision
```powershell
kubectl get replicasets -n default -l app=chefs --show-labels
kubectl get pods -n default -l app=chefs --show-labels
kubectl rollout history -n default deployment/chefs
```
Compare the `pod-template-hash` label with the ReplicaSet's generated suffix. The exact hash may differ in a new run; do not hard-code it into verification commands.

## Expected behavior
- Deployment `chefs` declares three desired replicas.
- The Deployment controller manages a ReplicaSet.
- The ReplicaSet controller maintains three matching Pods.
- The ReplicaSet's `ownerReferences` identifies the Deployment; the Pods' `ownerReferences` identify the ReplicaSet.
- The Pod template hash distinguishes a ReplicaSet's template; it is not an ownership reference.

## Observed result (reported from the original Mission 3 review)
- One ReplicaSet named `chefs-6cd9564575` maintained three Pods.
- ReplicaSet and Pod owner references formed the expected chain.
- Pod label `pod-template-hash=6cd9564575` matched the ReplicaSet suffix.
- Rollout history showed revision **1**.
- The Deployment had no owner.

**Evidence status:** Reported in `missions/03-deployments/notes.md`. Raw terminal logs were not supplied for independent verification here. The exact ReplicaSet suffix and revision are observations from that run, not guaranteed values for a new run.

## Explanation
`ownerReferences` records API-object ownership, which is relevant to garbage collection. It is **not** a command flow. The Deployment controller reconciles ReplicaSets, and the ReplicaSet controller creates or deletes Pods to meet its desired count. The scheduler and kubelet handle placement and container execution separately.

## Verification checklist
- [ ] Correct cluster context and namespace confirmed.
- [ ] Deployment exists and has `spec.replicas: 3`.
- [ ] ReplicaSet owner reference points to `chefs`.
- [ ] Pod owner references point to the ReplicaSet.
- [ ] Pod template hash and ReplicaSet suffix inspected.
- [ ] Rollout revision checked; actual values recorded for this run.

## Cleanup
None for a read-only inspection. If you explicitly created `chefs` only for a disposable practice run, decide separately whether to remove it; do **not** run deletion as an automatic cleanup step because later Mission 3 exercises reuse the Deployment.

## Related learning resources
- [Mission 3 notes](../notes.md)
- [Workflow 1: Deployment ownership](../../../flows/mission-03-workflows.md#1-deployment-ownership)
- [Reusable commands](../../../reference/commands.md)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

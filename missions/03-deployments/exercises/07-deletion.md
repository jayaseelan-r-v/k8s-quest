# Mission 03 · Exercise 7: Cascading and orphan deletion

## Objective
Compare normal Deployment deletion with `--cascade=orphan`, then verify that an orphan ReplicaSet can still maintain its Pods independently of a Deployment.

## Prerequisites
- **Disposable** local kind `quest` cluster, namespace `default`, PowerShell 5.1.
- `chefs` Deployment exists, with its associated ReplicaSets and Pods. Inspect exact resource names and ownership before deletion.
- **Destructive lab:** The commands delete Deployments, ReplicaSets and Pods. Never run on shared/production resources. Confirm context and namespace before each deletion.

## Situation
A Deployment owns ReplicaSets, which own Pods. What survives when the Deployment is deleted normally versus orphaned?

## Task
Delete the Deployment normally, recreate it, orphan it, delete one Pod to test ReplicaSet reconciliation, and finally remove the orphan ReplicaSet and its dependent Pods.

## Commands (PowerShell 5.1)
### 1. Record the ownership tree
```powershell
kubectl config current-context
kubectl get deployment,replicaset,pods -n default -l app=chefs
kubectl get replicasets -n default -l app=chefs -o yaml
kubectl get pods -n default -l app=chefs -o yaml
```
Confirm you are on the intended disposable local cluster and that the resources belong to this lab.

### 2. Normal cascading deletion
```powershell
kubectl delete -n default deployment chefs
kubectl get deployment,replicaset,pods -n default -l app=chefs
```
Garbage collection is asynchronous. Recheck until dependents are removed; do not assume they disappear in a strict instantaneous order.

### 3. Recreate the Deployment
```powershell
kubectl apply -n default -f missions/03-deployments/chefs.yaml
kubectl rollout status -n default deployment/chefs --timeout=180s
kubectl get deployment,replicaset,pods -n default -l app=chefs
kubectl rollout history -n default deployment/chefs
```
Compare the template hash suffix with the prior run and inspect new object identities. A matching hash does not mean the old ReplicaSet object or revision history was preserved.

### 4. Orphan the ReplicaSet and Pods
```powershell
kubectl delete -n default deployment chefs --cascade=orphan
kubectl get replicasets -n default -l app=chefs -o yaml
kubectl get pods -n default -l app=chefs
```
Confirm the ReplicaSet has no Deployment owner reference, while Pods still reference their ReplicaSet.

### 5. Test orphan ReplicaSet reconciliation
Identify one Pod belonging to the orphan ReplicaSet, then replace `POD_NAME` with its exact name:
```powershell
kubectl delete -n default pod POD_NAME
kubectl get pods -n default -l app=chefs
kubectl describe replicaset -n default REPLICASET_NAME
```
Replace `REPLICASET_NAME` with the actual orphan ReplicaSet name. Inspect `SuccessfulCreate` Events and the new Pod name. Do not assume the same Pod is resurrected.

### 6. Final cleanup: delete orphan ReplicaSet
After verifying its exact name and ownership, run:
```powershell
kubectl delete -n default replicaset REPLICASET_NAME
kubectl get deployment,replicaset,pods -n default -l app=chefs
```
Wait for dependent Pods to disappear. Do not delete a similarly named ReplicaSet without verifying its identity.

## Expected behavior
- Normal cascading deletion eventually removes the Deployment, owned ReplicaSets and their Pods.
- Reapplying the same Pod template may yield the same template-hash suffix but creates new API objects and fresh revision history.
- Orphan deletion removes the Deployment and its ownership link to the ReplicaSet, while leaving the ReplicaSet and Pods.
- The orphan ReplicaSet controller can still replace a deleted matching Pod.
- Deleting that ReplicaSet normally eventually removes its dependent Pods.

## Observed result (reported)
- Normal deletion removed the Deployment, ReplicaSets and Pods.
- Recreating the same template yielded the same hash suffix but new object identity and revision history.
- `--cascade=orphan` left ReplicaSet and Pods; ReplicaSet showed `OWNER <none>`.
- Deleting one Pod resulted in replacement (`SuccessfulCreate` reported).
- Deleting the orphan ReplicaSet removed remaining Pods; final result was `No resources found` for `chefs` objects.
- Re-adoption by a newly applied Deployment was **not tested**.

## Evidence and interpretation
These are **reported observations** from `missions/03-deployments/notes.md` (reviewed with Claude). Raw terminal logs were not supplied for independent reproduction. Names, timings and revision numbers may differ in a fresh run.

## Explanation
Ownership controls dependent-resource garbage collection, not whether a ReplicaSet controller can reconcile Pods. Orphaning removes the Deployment's ownership relationship but does not disable the orphan ReplicaSet controller. Rollout and revision management from the deleted Deployment are lost.

## Verification checklist
- [ ] Context, namespace and ownership recorded before deletion.
- [ ] Normal cascading deletion verified after asynchronous cleanup.
- [ ] Recreated objects distinguished from previous objects.
- [ ] Orphan ReplicaSet has no Deployment owner reference.
- [ ] Pods still owned by ReplicaSet.
- [ ] Deleted Pod replaced by orphan ReplicaSet.
- [ ] Final cleanup verified without claiming re-adoption.

## Cleanup
This experiment's final cleanup removes the orphan ReplicaSet and its Pods. Confirm no `chefs` Deployment, ReplicaSet or Pods remain in `default`. Do not update `progress.json` solely because this guide was created.

## Related workflows
- [Workflow 6A: Cascading deletion](../../../flows/mission-03-workflows.md#6a-cascading-deletion)
- [Workflow 6B: Orphan deletion](../../../flows/mission-03-workflows.md#6b-orphan-deletion)

## References
- [Mission 3 notes](../notes.md)
- [Reusable commands](../../../reference/commands.md)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes garbage collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/)

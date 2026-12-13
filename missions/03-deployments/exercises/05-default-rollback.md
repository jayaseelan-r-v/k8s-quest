# Mission 03 · Exercise 5: Default rollback and revision history

## Objective
Investigate what `kubectl rollout undo` restores after a failed rollout, how the rollback creates a new revision, and when an existing ReplicaSet and matching Pods can be reused.

## Prerequisites
- Disposable local kind `quest` cluster; namespace `default`; PowerShell 5.1.
- A failed Deployment rollout from Exercise 4 and an available previous revision. **Do not assume the previous revision is healthy.**
- Original reported history was `1, 2, 3, 4`, with revision 4 failed. Your fresh run may have different history; inspect before undo.

## Situation
Revision 4 uses an invalid image. The previous revision in the recorded experiment was revision 3 with `nginx:1.23`, even though another historical revision had a different image.

## Task
Inspect revision history, perform a default rollback, and verify the restored Pod template, ReplicaSet reuse, Pods and new revision.

## Commands (PowerShell 5.1)
### 1. Inspect available revisions before acting
```powershell
kubectl config current-context
kubectl rollout history -n default deployment/chefs
kubectl get deployment chefs -n default
kubectl get replicasets -n default -l app=chefs
kubectl get pods -n default -l app=chefs -o wide
```
To inspect a candidate historical revision (substitute an existing revision number):
```powershell
kubectl rollout history -n default deployment/chefs --revision=3
```
**Decision checkpoint:** If the previous revision is not the version you intend to restore, do not run default undo. Use Exercise 6 for explicit targeting instead.

### 2. Undo the latest rollout
```powershell
kubectl rollout undo -n default deployment/chefs
kubectl rollout status -n default deployment/chefs --timeout=180s
```

### 3. Verify the result
```powershell
kubectl rollout history -n default deployment/chefs
kubectl get deployment chefs -n default -o yaml
kubectl get replicasets -n default -l app=chefs --show-labels
kubectl get pods -n default -l app=chefs -o wide
kubectl describe deployment chefs -n default
kubectl get events -n default --sort-by=.metadata.creationTimestamp
```
Compare Pod names and ages before and after. Check actual image and availability, not revision number alone.

## Expected behavior
- Default undo selects the previous available Deployment revision's Pod template.
- A rollback is recorded as a **new revision** rather than simply decrementing the current revision number.
- A matching historical ReplicaSet may be reused; already-matching healthy Pods may remain in place.
- Successful recovery still requires verification of Pod readiness and application behavior.

## Observed result (reported)
- Failed revision **4** rolled back to the previous template `nginx:1.23`.
- A new revision **5** was recorded; history changed from **1, 2, 3, 4** to **1, 2, 4, 5**.
- Matching ReplicaSet `chefs-7b7658444c` was reused and three matching Pods were retained with unchanged names/ages.
- Bad ReplicaSet scaled to zero and its Pod was deleted.

## Evidence and interpretation
These are **reported observations** from `missions/03-deployments/notes.md` (reviewed with Claude). Raw terminal logs were not supplied for independent reproduction. Names, timings and revision numbers may differ in a fresh run.

## Explanation
Revision numbers identify rollout history, not a guarantee of health. Reusing a matching ReplicaSet is consistent with Deployment reconciliation and can avoid unnecessary Pod replacement. History retention and exact numbering are environment-specific.

## Verification checklist
- [ ] Available revisions inspected before undo.
- [ ] Previous revision's template confirmed as intended target.
- [ ] New revision recorded after undo.
- [ ] Restored image and ReplicaSet identified.
- [ ] Pod names/ages and readiness compared.
- [ ] Application health not inferred solely from Deployment availability.

## Cleanup
No automatic deletion. Leave the recovered Deployment in place for Exercise 6. Do not blindly re-run undo: the previous revision can change after a rollback.

## Related workflow
[Workflow 5A: Default rollback](../../../flows/mission-03-workflows.md#5a-default-rollback)

## References
- [Mission 3 notes](../notes.md)
- [Reusable commands](../../../reference/commands.md)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

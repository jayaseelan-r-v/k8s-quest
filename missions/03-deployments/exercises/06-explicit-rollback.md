# Mission 03 · Exercise 6: Explicit rollback and controller authority

## Objective
Restore a selected historical Deployment revision and investigate why the Deployment controller reverses manual replica-count changes to its managed ReplicaSets.

## Prerequisites
- Disposable local kind `quest` cluster; namespace `default`; PowerShell 5.1.
- Deployment `chefs` exists after Exercise 5 with revision history available. In the reported run, revision 5 was active and revision 2 held `nginx:1.27-alpine`.
- **Never assume revision 2 exists in a new run.** Inspect history and template first. Manual ReplicaSet scaling creates temporary Pods and must be confined to a disposable lab.

## Situation
A previous template is needed explicitly. After restoring it, we test whether manual scaling of the Deployment's active and historical ReplicaSets persists.

## Task
Select a known historical revision, verify the restored template and revision, then observe Deployment controller authority over ReplicaSet replica counts.

## Commands (PowerShell 5.1)
### 1. Inspect revision history and choose target
```powershell
kubectl config current-context
kubectl rollout history -n default deployment/chefs
kubectl rollout history -n default deployment/chefs --revision=2
kubectl get replicasets -n default -l app=chefs --show-labels
```
Proceed only if revision 2 is present and is the intended template. Otherwise choose a verified available revision and adjust the command.

### 2. Explicitly roll back
```powershell
kubectl rollout undo -n default deployment/chefs --to-revision=2
kubectl rollout status -n default deployment/chefs --timeout=180s
kubectl rollout history -n default deployment/chefs
kubectl get replicasets -n default -l app=chefs
kubectl get pods -n default -l app=chefs -o wide
```
Check the image and new revision in the output. In a new run, the revision number may differ from the recorded revision 6.

### 3. Identify managed ReplicaSets before manual scaling
```powershell
kubectl get replicasets -n default -l app=chefs -o wide
kubectl describe deployment chefs -n default
```
Record the **actual** active and historical ReplicaSet names. The reported run reused `chefs-5469ffbc97`, but names and active/historical status must be verified anew.

### 4. Manual scaling test (disposable lab only)
Replace `ACTIVE_REPLICASET_NAME` and `OLD_REPLICASET_NAME` with the verified resource names. Do not paste the placeholders unchanged.
```powershell
kubectl scale -n default replicaset/ACTIVE_REPLICASET_NAME --replicas=5
kubectl scale -n default replicaset/OLD_REPLICASET_NAME --replicas=1
kubectl get replicasets -n default -l app=chefs --watch
```
Stop the watch with Ctrl+C. The Deployment controller may correct the counts before all temporary Pods appear; do not rely on a guaranteed timing sequence.

### 5. Verify controller authority
```powershell
kubectl get replicasets -n default -l app=chefs
kubectl get pods -n default -l app=chefs
kubectl describe deployment chefs -n default
kubectl get events -n default --sort-by=.metadata.creationTimestamp
```
Look for `ScalingReplicaSet` Events from `deployment-controller`. These are stronger evidence of the responsible controller than Pod creation/deletion alone.

## Expected behavior
- Explicit undo selects an available revision's Pod template and records it as a new active revision.
- An existing matching ReplicaSet may be reused.
- Deployment controller reconciles the replica counts of its managed ReplicaSets, overriding conflicting manual scaling.
- ReplicaSet controllers separately create or delete Pods in response to their own desired counts.

## Observed result (reported)
- `--to-revision=2` restored `nginx:1.27-alpine` and reused `chefs-5469ffbc97`.
- New revision **6** was recorded; history changed from **1, 2, 4, 5** to **1, 4, 5, 6**.
- Manual active ReplicaSet scaling **3 → 5** was corrected **5 → 3**; historical ReplicaSet **0 → 1** was corrected **1 → 0**.
- Temporary Pods appeared and were removed. `ScalingReplicaSet` Events were attributed to `deployment-controller`.

## Evidence and interpretation
These are **reported observations** from `missions/03-deployments/notes.md` (reviewed with Claude). Raw terminal logs were not supplied for independent reproduction. Names, timings and revision numbers may differ in a fresh run.

## Explanation
The Deployment controller is authoritative for its managed ReplicaSet distribution. The ReplicaSet controller maintains Pods for each ReplicaSet. These reconciliation loops are asynchronous and can overlap. Directly scaling a Deployment-managed ReplicaSet is not a durable way to change Deployment capacity.

## Verification checklist
- [ ] Target revision exists and its template was inspected.
- [ ] Explicit rollback restored intended image/template.
- [ ] New active revision and ReplicaSet recorded.
- [ ] Active and historical ReplicaSets correctly identified before scaling.
- [ ] Manual changes observed or rapidly corrected.
- [ ] Deployment-controller Events checked.

## Cleanup
Confirm the Deployment is back at its intended three replicas and historical ReplicaSets are at their Deployment-managed counts. Do not delete them: Exercise 7 investigates ownership and deletion separately.

## Related workflows
- [Workflow 5B: Explicit rollback](../../../flows/mission-03-workflows.md#5b-explicit-rollback)
- [Workflow 2B: Controller authority](../../../flows/mission-03-workflows.md#2b-controller-authority)

## References
- [Mission 3 notes](../notes.md)
- [Reusable commands](../../../reference/commands.md)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

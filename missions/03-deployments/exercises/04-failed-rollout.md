# Mission 03 · Exercise 4: Invalid-image rollout and troubleshooting

## Objective
Diagnose a stalled Deployment rollout caused by `nginx:doesnotexist` while distinguishing Pod phase, container Waiting reason, command timeout and Deployment progress deadline.

## Prerequisites
- Disposable local kind `quest` cluster; namespace `default`; PowerShell 5.1.
- Three healthy `chefs` replicas from the previous experiment. Confirm the current image and strategy before proceeding.
- **This intentionally creates a failing rollout.** Do not use on a shared/production workload. Have Exercise 5 available for recovery.

## Situation
Three old Pods are available. The Deployment's image is changed to an invalid tag, preventing the new Pod from starting.

## Task
Trigger the failure, inspect new/old ReplicaSets, Pod status and Events, distinguish timeouts, and determine whether Kubernetes automatically rolls back.

## Commands (PowerShell 5.1)
### 1. Confirm baseline
```powershell
kubectl config current-context
kubectl get deployment chefs -n default
kubectl get replicasets -n default -l app=chefs
kubectl get pods -n default -l app=chefs
kubectl rollout history -n default deployment/chefs
```

### 2. Introduce the invalid image
```powershell
kubectl set image -n default deployment/chefs nginx=nginx:doesnotexist
kubectl get deployment chefs -n default
kubectl get replicasets -n default -l app=chefs
kubectl get pods -n default -l app=chefs
```

### 3. Diagnose rather than guessing
```powershell
kubectl describe deployment chefs -n default
kubectl get pods -n default -l app=chefs -o wide
kubectl get events -n default --sort-by=.metadata.creationTimestamp
kubectl rollout status -n default deployment/chefs --timeout=60s
```
Identify the new Pod by its image/ReplicaSet before running:
```powershell
kubectl describe pod -n default NEW_POD_NAME
```
Replace `NEW_POD_NAME` with the actual new Pod name. The `rollout status` timeout is a **client-side wait**, not an automatic rollback or the same thing as `progressDeadlineSeconds`.

### 4. Check progress condition later
```powershell
kubectl describe deployment chefs -n default
kubectl get deployment chefs -n default -o yaml
kubectl get replicasets -n default -l app=chefs
```
The `ProgressDeadlineExceeded` condition may not appear until the configured progress deadline elapses; do not expect it immediately after the 60-second CLI timeout.

## Expected behavior
- A new ReplicaSet requests a Pod using the invalid image.
- Image pull fails; the Pod may show phase `Pending`, while the container reports Waiting reason `ImagePullBackOff`.
- New Pods do not become Ready; with three replicas and zero rounded-down `maxUnavailable`, the three old available Pods can remain available.
- Kubernetes reports lack of rollout progress but **does not automatically undo** the Deployment.

## Observed result (reported)
- Three old Pods remained available; one new Pod was `Pending` with `ImagePullBackOff` container reason.
- Reported status: `READY 3/3`, `UP-TO-DATE 1`, `AVAILABLE 3`.
- `kubectl rollout status --timeout=60s` timed out; later `Progressing=False` with `ProgressDeadlineExceeded` was reported.
- No automatic rollback occurred. Deployment availability was **not** evidence of successful application traffic.

## Evidence and interpretation
These are **reported observations** from `missions/03-deployments/notes.md` (reviewed with Claude). Raw terminal logs were not supplied for independent reproduction. Names, timings and revision numbers may differ in a fresh run.

## Explanation
Pod phase, container Waiting reason, Deployment conditions and CLI timeout describe different layers. Use Pod Events and the image specification to identify the image-pull failure; do not mistake `READY 3/3` for a successful new rollout.

## Verification checklist
- [ ] Invalid image confirmed in new Pod template.
- [ ] New Pod's phase and container Waiting reason checked separately.
- [ ] Image-pull Events inspected.
- [ ] Old available replicas distinguished from updated replicas.
- [ ] Client timeout distinguished from Deployment progress deadline.
- [ ] No automatic rollback assumed.

## Cleanup
**Proceed to Exercise 5** to inspect and deliberately roll back. If you are stopping here, explicitly choose a known-good image or revision and verify recovery; do not leave a failing Deployment unintentionally.

## Related workflow
[Workflow 4: Failed rollout](../../../flows/mission-03-workflows.md#4-failed-rollout)

## References
- [Mission 3 notes](../notes.md)
- [Reusable commands](../../../reference/commands.md)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

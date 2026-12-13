# Mission 03 · Exercise 3: Rolling update

## Objective
Observe how a Deployment rolls the `chefs` Pods from `nginx:1.27` to `nginx:1.27-alpine` using coordinated ReplicaSet scaling and default RollingUpdate limits.

## Prerequisites
- Disposable local kind `quest` cluster; namespace `default`; PowerShell 5.1 from repository root.
- `chefs` Deployment with **3 Ready replicas** running `nginx:1.27` after Exercise 2. Check actual state first. If it differs, do not assume the commands reproduce the recorded experiment.
- This changes the live Deployment Pod template. Do not run against shared/production workloads.

## Situation
Three Pods run the old NGINX image. We want to change the image while maintaining availability according to Deployment rollout constraints.

## Task
Change the image, watch old/new ReplicaSets and Pods, inspect rollout history and Events, and explain `maxSurge` versus `maxUnavailable`.

## Commands (PowerShell 5.1)
### 1. Record baseline
```powershell
kubectl config current-context
kubectl get deployment chefs -n default
kubectl get replicasets -n default -l app=chefs
kubectl get pods -n default -l app=chefs -o wide
kubectl rollout history -n default deployment/chefs
kubectl get deployment chefs -n default -o yaml
```
Check container name `nginx`, image `nginx:1.27`, desired replicas `3`, and strategy. The image in `chefs.yaml` remains unchanged unless you explicitly edit that file.

### 2. Watch the rollout
In a separate PowerShell window, optionally start a Pod watch before the update:
```powershell
kubectl get pods -n default -l app=chefs --watch
```
Stop with Ctrl+C after observing. In the original terminal, update the image:
```powershell
kubectl set image -n default deployment/chefs nginx=nginx:1.27-alpine
kubectl rollout status -n default deployment/chefs --timeout=180s
```
If the command times out, inspect status and Events. Do not claim success based solely on the command returning.

### 3. Inspect ReplicaSets, history and Events
```powershell
kubectl get replicasets -n default -l app=chefs --show-labels
kubectl get pods -n default -l app=chefs -o wide
kubectl rollout history -n default deployment/chefs
kubectl describe deployment chefs -n default
kubectl get events -n default --sort-by=.metadata.creationTimestamp
```
For closer inspection of the running images:
```powershell
kubectl get pods -n default -l app=chefs -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.spec.containers[0].image}{"`n"}{end}'
```
If your PowerShell quoting or JSONPath output behaves unexpectedly, use `kubectl get pods -o yaml` instead of altering the experiment's underlying state.

## Expected behavior
- Updating `.spec.template` initiates a new Deployment rollout; a new ReplicaSet is normally created for the new Pod template.
- With three desired replicas and default `maxSurge: 25%`, surge rounds **up to 1**; `maxUnavailable: 25%` rounds **down to 0**.
- Deployment controller coordinates ReplicaSet counts; ReplicaSet controllers reconcile Pods. Old and new ReplicaSet actions can overlap.
- New Pods must become available before the controller can reduce old available capacity under these limits. Terminating Pod objects can temporarily increase the visible count beyond four.

## Observed result (reported)
- Image changed from `nginx:1.27` to `nginx:1.27-alpine`.
- New ReplicaSet counts progressed **0 → 1 → 2 → 3**; old ReplicaSet **3 → 2 → 1 → 0**.
- First new Pod took approximately **9 seconds** to start; subsequent Pods approximately **1 second** each in that run.
- Different Pod names and template hashes and ReplicaSet scaling Events were observed.
- These timings are observations, not guaranteed Kubernetes performance.

## Evidence and interpretation
These are **reported observations** from `missions/03-deployments/notes.md` (reviewed with Claude). Raw terminal logs were not supplied for independent reproduction. Names, timings and revision numbers may differ in a fresh run.

## Explanation
`maxSurge` and `maxUnavailable` constrain rollout progression, not end-user traffic health. A new Pod template creates a new revision; scaling replicas alone does not.

## Verification checklist
- [ ] Original image and three-replica baseline recorded.
- [ ] New image visible in the Deployment Pod template and Pods.
- [ ] Old and new ReplicaSet transitions observed.
- [ ] Desired number of available replicas checked.
- [ ] Rollout history and Events inspected.

## Cleanup
Do not delete the Deployment. The next experiment intentionally applies an invalid image to the current healthy Deployment. If you repeat this exercise independently, record your actual resulting image and revision before moving on.

## Related workflow
[Workflow 3: Rolling update](../../../flows/mission-03-workflows.md#3-rolling-update)

## References
- [Mission 3 notes](../notes.md)
- [Reusable commands](../../../reference/commands.md)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

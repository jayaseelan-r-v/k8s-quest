# Mission 03 · Exercise 2: Scaling without a rollout

## Objective
Scale the `chefs` Deployment from **3 → 5 → 3** replicas and verify that changing `.spec.replicas` does not create a new ReplicaSet or rollout revision.

## Prerequisites
- Local kind cluster `quest`; original namespace `default`.
- Run PowerShell 5.1 from the `k8s-quest` repository root.
- `chefs` Deployment exists with **3 desired replicas** and a healthy baseline; its Pod template has not been modified during this exercise.
- Check `kubectl config current-context` and the existing workload before changing replicas. Do not run this against a shared or production cluster.
- If the Deployment is missing, refer to [Exercise 1](01-ownership.md) for the optional local-lab setup using `chefs.yaml`.

## Situation
The Deployment has three NGINX Pods at revision 1 in the reported experiment. We want more capacity temporarily without updating the NGINX image or other Pod-template fields.

## Task
Scale to five replicas, inspect the Deployment, ReplicaSet, Pods, Events and rollout history, then scale back to three. Determine whether scaling created a new revision.

## Commands (PowerShell 5.1)

### 1. Record the baseline
```powershell
kubectl config current-context
kubectl get deployment chefs -n default
kubectl get replicasets -n default -l app=chefs --show-labels
kubectl get pods -n default -l app=chefs -o wide
kubectl rollout history -n default deployment/chefs
```
Record the current ReplicaSet name, `pod-template-hash`, and revision before making changes. If the baseline is not three replicas, stop and resolve that difference rather than assuming the original state.

### 2. Scale from 3 to 5
```powershell
kubectl scale -n default deployment/chefs --replicas=5
kubectl get deployment chefs -n default
kubectl get replicasets -n default -l app=chefs
kubectl get pods -n default -l app=chefs -o wide
```
To observe reconciliation, optionally run the following in a separate terminal while scaling:
```powershell
kubectl get pods -n default -l app=chefs --watch
```
Stop the watch with **Ctrl+C** when finished.

### 3. Verify readiness, events and unchanged revision
```powershell
kubectl rollout status -n default deployment/chefs --timeout=120s
kubectl get deployment chefs -n default
kubectl get replicasets -n default -l app=chefs --show-labels
kubectl rollout history -n default deployment/chefs
kubectl get events -n default --sort-by=.metadata.creationTimestamp
```
A rollout-status command can report completion for the current Deployment state, but does not establish end-user traffic health. If Pods are not Ready, inspect their status and Events instead of claiming success.

### 4. Scale from 5 back to 3
```powershell
kubectl scale -n default deployment/chefs --replicas=3
kubectl get deployment chefs -n default
kubectl get replicasets -n default -l app=chefs
kubectl get pods -n default -l app=chefs -o wide
kubectl rollout history -n default deployment/chefs
```
Compare the ReplicaSet and revision against the baseline. Observe which Pods are removed, but do not assume Kubernetes always deletes the newest Pods first.

## Expected behavior
- Deployment desired replica count changes from 3 to 5, then back to 3.
- Deployment controller reconciles the managed ReplicaSet's desired count.
- ReplicaSet controller creates or deletes Pods to match that count.
- Because `.spec.template` is unchanged, the same ReplicaSet is used and scaling alone does **not** create a new rollout revision.
- Readiness depends on successful scheduling, container startup and readiness checks; reaching five Ready Pods is not instantaneous or guaranteed.

## Observed result (reported from the original Mission 3 review)
- Scaled **3 → 5 → 3** at revision **1**.
- No new ReplicaSet or rollout revision was created.
- Two additional Pods used the existing template hash.
- At one observation point, `spec=5 total=5 ready=5` was recorded after reconciliation.
- The two newly created Pods happened to be removed during scale-down in this run. This is **not** a universal newest-first deletion rule.

**Evidence status:** Reported in `missions/03-deployments/notes.md` following the Claude exercise review. Raw terminal logs were not supplied for independent reproduction. A new run can produce different Pod names, timing and deletion choices.

## Explanation
Scaling changes `.spec.replicas`, not `.spec.template`. The Deployment controller adjusts the desired replica count of the appropriate ReplicaSet; the ReplicaSet controller reconciles the number of matching Pods. Updating the Pod template, by contrast, initiates a Deployment rollout and may create or reuse a different ReplicaSet.

## Verification checklist
- [ ] Context and namespace confirmed.
- [ ] Baseline desired replicas, ReplicaSet and revision recorded.
- [ ] Desired count changed to 5.
- [ ] Five Pods observed, with readiness separately checked.
- [ ] ReplicaSet name/template hash unchanged.
- [ ] No new revision from scaling alone.
- [ ] Desired count restored to 3.
- [ ] Pod deletion order recorded without generalizing it.

## Cleanup
The exercise's cleanup is **scaling back to three replicas**, not deleting the Deployment. Confirm the final desired count and leave `chefs` available for Exercise 3. Do not change `chefs.yaml`, `progress.json`, or other mission files merely to record this practice.

## Related learning resources
- [Mission 3 notes](../notes.md)
- [Workflow 2A: Deployment scaling](../../../flows/mission-03-workflows.md#2a-deployment-scaling)
- [Reusable commands](../../../reference/commands.md)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

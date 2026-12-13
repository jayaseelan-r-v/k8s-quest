# Mission 03: Deployments and Rollbacks

**Status:** See [progress.json](../../progress.json) for the current mission status.
**Environment:** local kind cluster `quest`, namespace `default`. The evidence below is reported from the Claude exercise review; raw terminal logs were not supplied here.

## Objective
Explain Deployment ownership and reconciliation, scaling versus rollout, safe updates, failed releases, rollback and cascading versus orphan deletion.

## My understanding
1. A Deployment declares replicas, a Pod template and rollout strategy; its controller manages ReplicaSets, whose controller manages Pods.
2. Changing replica count does not create a rollout revision; changing `.spec.template` does.
3. For three replicas, 25% `maxSurge` permits one additional non-terminating Pod, while 25% `maxUnavailable` rounds down to zero.
4. A failed rollout can report `ProgressDeadlineExceeded`; Kubernetes does not automatically undo it.
5. Rollback restores an earlier template as a new revision and can reuse a matching ReplicaSet.

## Hands-on exercise guides

Each exercise includes prerequisites, commands, expected behavior,
reported observations, verification and cleanup.

1. [Experiment 1: Deployment Ownership](exercises/01-ownership.md)
2. [Experiment 2: Deployment Scaling](exercises/02-scaling.md)
3. [Experiment 3: Rolling Update](exercises/03-rolling-update.md)
4. [Experiment 4: Failed Rollout](exercises/04-failed-rollout.md)
5. [Experiment 5: Default Rollback](exercises/05-default-rollback.md)
6. [Experiment 6: Explicit Rollback and Controller Authority](exercises/06-explicit-rollback.md)
7. [Experiment 7: Cascading and Orphan Deletion](exercises/07-deletion.md)

**Visual reference:** [Mission 3 Mermaid Workflows](../../flows/mission-03-workflows.md)

The exercise guides preserve reported observations; they do not
represent newly executed laboratory tests.

## Hands-on practice

### Experiment 1: Ownership chain
- **Situation:** `chefs` Deployment with three NGINX Pods.
- **Task:** Identify Deployment, ReplicaSet and Pod owners.
- **Action:** Inspected Deployments, ReplicaSets, Pods, owner references, labels and rollout history.
- **Observed result:** One ReplicaSet `chefs-6cd9564575` with three Pods; revision 1. Pods referenced the ReplicaSet, which referenced the Deployment. The Deployment had no owner.
- **Explanation:** `ownerReferences` represent ownership; `pod-template-hash` distinguishes templates.
- **Evidence:** Pod label `pod-template-hash=6cd9564575` matched the ReplicaSet suffix.
- **Cleanup:** None; read-only.

### Experiment 2: Scaling without rollout
- **Situation:** Three replicas at revision 1.
- **Task:** Test scaling versus revision creation.
- **Action:** Scaled 3 → 5 → 3, watched Pods and Events.
- **Observed result:** No new ReplicaSet or revision; two new Pods used the existing template hash. The newly created Pods were removed on scale-down in this run.
- **Explanation:** Scaling changes replica count, not the Pod template. Do not generalize newest-first deletion as a universal rule.
- **Evidence:** `spec=5 total=5 ready=5` was captured after reconciliation; a transient gap was not observed at that moment.
- **Cleanup:** Returned to three replicas.

### Experiment 3: Rolling update
- **Situation:** Three Pods on `nginx:1.27`.
- **Task:** Observe update to `nginx:1.27-alpine`.
- **Action:** Used `kubectl set image`, rollout history, Events and a Pod watch.
- **Observed result:** New ReplicaSet scaled 0→1→2→3; old ReplicaSet 3→2→1→0. First new Pod took approximately nine seconds to start; subsequent Pods approximately one second, as reported.
- **Explanation:** Surge allowed an extra Pod while zero unavailable constrained old-Pod removal until replacement availability. Terminating Pods may briefly make `kubectl get pods` show more than four objects.
- **Evidence:** New and old ReplicaSet scale events, different Pod names and hashes.
- **Cleanup:** No immediate cleanup; next experiment reused the Deployment.

### Experiment 4: Invalid-image rollout
- **Situation:** Healthy existing Pods; new image tag intentionally invalid.
- **Task:** Diagnose a stalled release.
- **Action:** Set image to `nginx:doesnotexist`; checked rollout status, Deployment conditions and Pod Events.
- **Observed result:** Three old Pods remained available; one new Pod was in `Pending` phase with container reason `ImagePullBackOff`. `rollout status --timeout=60s` timed out. Later the `Progressing` condition was False with `ProgressDeadlineExceeded`.
- **Explanation:** New Pod never became Ready; the rollout stalled without automatic rollback. Deployment availability is not proof of successful user traffic.
- **Evidence:** Reported `READY 3/3`, `UP-TO-DATE 1`, `AVAILABLE 3` and Pod image-pull Events.
- **Cleanup:** Rolled back in Experiment 5.

### Experiment 5: Default rollback
- **Situation:** Failed revision 4; history 1, 2, 3, 4.
- **Task:** Inspect rollback behavior and revision bookkeeping.
- **Action:** Ran `kubectl rollout undo deploy/chefs`, then inspected history, Pods, ReplicaSets and Events.
- **Observed result:** History became 1, 2, 4, 5; previous template `nginx:1.23` was restored. Existing ReplicaSet `chefs-7b7658444c` and three Pods were retained; bad ReplicaSet scaled to zero and its Pod was deleted.
- **Explanation:** Undo targeted the previous revision, not necessarily a verified healthy one. Reusing a matching ReplicaSet avoided creating another ReplicaSet or replacing the already-matching healthy Pods in this run.
- **Evidence:** Revision 5, unchanged Pod names/ages, scale-down and deletion Events.
- **Cleanup:** Continued to explicit rollback experiment.

### Experiment 6: Explicit rollback and controller authority
- **Situation:** Revision 5 active; revision 2 used `nginx:1.27-alpine`.
- **Task:** Roll back explicitly and test manual ReplicaSet scaling.
- **Action:** `kubectl rollout undo deploy/chefs --to-revision=2`; then manually scaled active and old ReplicaSets.
- **Observed result:** History 1, 4, 5, 6; matching ReplicaSet `chefs-5469ffbc97` reused. Manual changes (active 3→5 and old 0→1) were rapidly reconciled back. Temporary Pods were created and deleted.
- **Explanation:** Deployment controller manages replica counts for its ReplicaSets. The deciding evidence was `ScalingReplicaSet` Events sourced from `deployment-controller`, not merely Pod creation/deletion Events.
- **Evidence:** Reported scale-down 5→3 and 1→0; revision and revision-history annotations.
- **Cleanup:** Continued to deletion experiment.

### Experiment 7: Cascade versus orphan deletion
- **Situation:** Deployment with historical ReplicaSets.
- **Task:** Compare normal deletion, recreation and orphan deletion.
- **Action:** Deleted Deployment normally; reapplied [`chefs.yaml`](chefs.yaml); deleted with `--cascade=orphan`; deleted a Pod; finally deleted the orphan ReplicaSet.
- **Observed result:** Normal deletion removed Deployment, ReplicaSets and Pods. Recreating the same template produced the same hash suffix but new object identity and revision history. Orphaning left the ReplicaSet and Pods; the ReplicaSet replaced a deleted Pod. Deleting the ReplicaSet removed remaining Pods.
- **Explanation:** Orphaned ReplicaSets lose their Deployment owner, but Pods remain controlled by their ReplicaSet. Rollout and rollback management is lost. Re-adoption by a newly applied Deployment was not tested.
- **Evidence:** `OWNER <none>` for ReplicaSet; `SuccessfulCreate` for replacement Pod; final `No resources found` for chefs objects.
- **Cleanup:** Reported complete; no chefs resources remained.

## Key takeaways
1. Identify **which API object changed** and **which controller reconciled it**, not only the visible result.
2. Scaling and template updates are different operations.
3. Read `maxSurge` and `maxUnavailable` as rollout constraints, not guarantees of application-level health.
4. Revision numbers can change on rollback; inspect history and target explicitly when safety matters.
5. Orphaned ReplicaSets still control Pods, but no Deployment controls the ReplicaSets.

## Next revision
Explain in 60 seconds why manual ReplicaSet scaling was reverted, citing the Deployment controller Events. Later test readiness probes and real Service traffic during an unhealthy release; neither was established by this mission.

## References
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Garbage collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/)
- [Architecture reference](../../reference/architecture.md) · [Commands](../../reference/commands.md) · [Interview questions](../../interview/questions.md) · [Scenarios](../../interview/scenarios.md)

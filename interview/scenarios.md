# Scenario Q&A

**Pattern:** Situation → Investigation → Root cause → Resolution → Verification.

## Mission 1: Cluster

### Scenario 1. Local kind cluster unavailable after Windows restart
- **Situation:** `kubectl get nodes` fails.
- **Investigation:** Check Podman machine, containers, kind clusters, context and exact error.
- **Root cause:** Stopped machine/container or stale endpoint are possibilities; original logs not retained.
- **Resolution:** Restore stopped runtime components and correct endpoint if necessary.
- **Verification:** Nodes Ready; `/readyz` responds.

### Scenario 2. Node NotReady
- **Situation:** API reachable, node NotReady.
- **Investigation:** `kubectl describe node NODE_NAME`, conditions, Events and kubelet/runtime.
- **Root cause:** Not confirmed until evidence is inspected.
- **Resolution:** Fix diagnosed node or connectivity issue.
- **Verification:** Node Ready and expected workloads recovered.

## Mission 2: Pods

### Scenario 1. Unschedulable CPU request
- **Situation:** `greedy` Pending with NODE `<none>`.
- **Investigation:** `kubectl describe pod greedy`, FailedScheduling Events.
- **Root cause:** 100-core request exceeds eligible node allocatable CPU (reported experiment).
- **Resolution:** Right-size request or add suitable capacity.
- **Verification:** Pod schedules; clean up test afterward.

### Scenario 2. ImagePullBackOff
- **Situation:** Container Waiting after failed image pull.
- **Investigation:** Events, image reference, registry access and connectivity.
- **Root cause:** Event-dependent; invalid tag, auth or connectivity are possibilities.
- **Resolution:** Correct the verified problem.
- **Verification:** Image pulls and container starts.

**Sources:** [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/), [Debug cluster](https://kubernetes.io/docs/tasks/debug/debug-cluster/).

## Mission 3: Deployments and rollbacks

### Scenario 1. Invalid image stalls rollout
- **Situation:** Three old replicas available; one new Pod cannot pull its image.
- **Investigation:** Inspect Deployment conditions, ReplicaSets, new Pod Events and image reference.
- **Root cause:** Reported lab: invalid tag caused `ImagePullBackOff`.
- **Resolution:** Correct the tag or explicitly roll back to a verified revision.
- **Verification:** Rollout completes, desired replicas are updated and application health is checked separately.

### Scenario 2. Previous revision is not known good
- **Situation:** Latest release is broken and plain `undo` may restore another unsuitable version.
- **Investigation:** Inspect `kubectl rollout history` and revision templates.
- **Root cause:** Recovery-target uncertainty, not a Kubernetes controller fault.
- **Resolution:** Use `kubectl rollout undo deploy/chefs --to-revision=N` with a verified target.
- **Verification:** Correct image/template, new revision, healthy Pods and traffic checks.

### Scenario 3. Deployment deleted with orphaned ReplicaSets
- **Situation:** Deployment missing, but ReplicaSets and Pods remain.
- **Investigation:** Check ownerReferences, selectors, current replicas and original Git manifest.
- **Root cause:** Reported lab used `--cascade=orphan`.
- **Resolution:** Carefully restore the desired Deployment from source control; verify whether adoption occurs rather than assuming it.
- **Verification:** Deployment ownership, replica counts and application traffic are correct.

### Scenario 4. Rollout succeeds but HTTP 500 errors rise
- **Situation:** New Pods start and become Ready while requests fail.
- **Investigation:** Check release correlation, traffic metrics, logs and readiness configuration.
- **Root cause:** Hypothetical, not reproduced in Mission 3; readiness may not test the failing path.
- **Resolution:** Follow incident procedure, stop exposure and restore a known-good release when warranted.
- **Verification:** Error rate recovers and the correct version serves requests.

**Sources:** [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [Garbage collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/).

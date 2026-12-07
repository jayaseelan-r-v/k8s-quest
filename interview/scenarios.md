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

# Mission 02: Pods and Scheduling Failures

**Status:** Practiced (based on my recorded experiments). **Lab:** Local kind cluster `quest` on Podman.

## My understanding

- A **Pod** is a deployable Kubernetes workload object containing one or more containers. Containers in the same Pod share its network namespace and may mount shared volumes.
- A Pod created without a controller is not automatically replaced after deletion. A Deployment-managed Pod is maintained through its ReplicaSet.
- The **scheduler** selects a suitable node using effective resource requests and other constraints. The **kubelet** on the assigned node manages the containers.
- `Pending` is a **Pod phase** that includes waiting for scheduling or container setup. `ImagePullBackOff` is a **container Waiting reason**, not a Pod phase.

See [Architecture](../../reference/architecture.md) and [Important Points](../../reference/important-points.md).

## Hands-on: Intentionally unschedulable Pod

**Situation:** I wanted to understand why a Pod remains Pending when it requests more CPU than the cluster can schedule.

**Task:** Configure `greedy.yaml` with a CPU request of `"100"` (100 CPU cores), intentionally exceeding the available capacity of my local node.

**Action:** Applied the manifest with `kubectl apply -f greedy.yaml`.

**Observed result (from my notes):** The Pod remained Pending with no assigned node. The scheduler could not satisfy its CPU request.

**Mechanism:**
1. `kubectl` submits the Pod manifest to the Kubernetes API server.
2. The API server accepts and stores the Pod object.
3. The scheduler evaluates unscheduled Pods against node resources and scheduling constraints.
4. No eligible node has enough allocatable CPU for this request.
5. The Pod stays unscheduled. The scheduling event is the decisive evidence, rather than the word `Pending` alone.

**Evidence to inspect:** `kubectl get pod greedy -o wide` for `NODE`; `kubectl describe pod greedy` for scheduling events such as `Insufficient cpu`.

**Cleanup:** `kubectl delete pod greedy` after the exercise. The original notes do not confirm whether cleanup was executed; check before repeating.

## Other practice reported in my earlier Claude review

- Compared bare Pods and Deployment-managed Pods, including owner references and replacement behavior.
- Investigated an intentionally invalid image tag and the resulting image-pull failure.

These are reported prior exercises; the current local notes primarily document the CPU-request experiment. Exact outputs for the other exercises are not reproduced here.

## What I learned

1. **CPU requests affect scheduling**. They are not the same as CPU limits.
2. **No node assigned + FailedScheduling event** points to a scheduler decision; it does not prove every Pending Pod has the same cause.
3. **Assigned node + container Waiting reason** shifts investigation toward image pulling, runtime, volumes or initialization.
4. A controller creates a **replacement Pod**, not a migrated copy of the original.

## Next revision

Repeat the `greedy.yaml` exercise, record the actual `kubectl describe` event and confirm cleanup. Then explain the difference between an unschedulable Pod and an image-pull failure without referring to these notes.

**References:** [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/), [Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/), [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/).

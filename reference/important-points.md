# Important Points

## Mission 1
1. Control plane manages desired state; nodes run workloads.
2. A Pod is not a container; it can contain multiple containers.
3. Scheduler assigns Pods; kubelet runs assigned containers.
4. API server handles Kubernetes API requests; etcd stores API data.
5. Deployment → ReplicaSet → Pod is ownership, not physical nesting.
6. CoreDNS, CNI and CSI are integrations/add-ons, not all control-plane processes.
7. kube-proxy is optional in some networking architectures.
8. kind uses containers as nodes; local practice is not production experience.
9. Managed Kubernetes responsibilities vary by provider and node mode.
10. Diagnose local runtime and kubeconfig before rebuilding a cluster.

## Mission 2

1. `Pending` is a Pod phase; `ImagePullBackOff` is a container Waiting reason.
2. `NODE <none>` indicates not yet bound; Events explain why.
3. CPU requests influence scheduling; CPU limits can throttle usage.
4. Pods are replaced, not moved; IPs should not be assumed stable.
5. Bare Pods and ReplicaSet-managed Pods have different replacement behavior.

**Sources:** [Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/), [Resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/).

## Mission 3: Deployments and rollbacks

1. Deployment owns ReplicaSets; ReplicaSet owns Pods.
2. Scaling replicas does not change the Pod template or create a rollout revision.
3. A Pod-template change triggers a rollout; matching historical ReplicaSets can be reused.
4. With three replicas and 25% defaults, surge is 1 and unavailable is 0.
5. Terminating Pods may make visible Pod object counts temporarily exceed the non-terminating surge bound.
6. Failed rollout does not mean automatic rollback; inspect `ProgressDeadlineExceeded`.
7. Rollback is a new revision; plain `undo` is not necessarily the last known-good release.
8. Deployment controller overrides manual replica changes to owned ReplicaSets.
9. Orphaning a Deployment leaves ReplicaSets and their Pods; ReplicaSets still replace deleted Pods.
10. Readiness and application-level error rates require separate verification.

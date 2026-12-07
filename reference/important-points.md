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

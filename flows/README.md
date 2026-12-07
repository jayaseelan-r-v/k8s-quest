# Kubernetes Visual Workflows

## Mission 1: Cluster architecture

![Kubernetes cluster architecture](cluster-architecture.png)

1. `kubectl` sends a request to the API server.
2. The API server processes API requests and uses etcd as its backing store.
3. Controllers and scheduler independently observe API state and reconcile or bind Pods through the API server.
4. Kubelet on the assigned node observes Pod specifications and works with the container runtime to start containers.
5. CoreDNS, CNI and CSI provide DNS, networking and storage integrations. `kube-proxy` is optional in some networking implementations.

**Important:** This is a logical component map, not a rigid synchronous sequence. In kind, control-plane and workload roles can be colocated on a node container.

**Sources:** [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/), [Cluster architecture](https://kubernetes.io/docs/concepts/architecture/), [kind](https://kind.sigs.k8s.io/docs/user/quick-start/).

Visual in this file was generated with Microsoft Copilot.

## Mission 2: Pod replacement

![Pod replacement flow](pod-replacement.png)

When a Deployment-managed Pod is deleted, the ReplicaSet reconciles desired replicas and creates a replacement Pod. Scheduler binds it to a node and kubelet starts its containers. Old Pod termination and replacement reconciliation may overlap. This diagram is illustrative; use [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) and [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) for precise behavior.

Visual in this file was generated with Microsoft Copilot.

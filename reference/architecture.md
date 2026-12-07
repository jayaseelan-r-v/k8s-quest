# Kubernetes Architecture

## Where an application runs
**Cluster → Node → Pod → Container → Application process.** A Pod can contain multiple containers sharing its network namespace and explicitly mounted volumes. **Deployment → ReplicaSet → Pod** is controller ownership, not physical containment.

## Components
| Component | Function |
|---|---|
| kube-apiserver | API entry point and request processing |
| etcd | Consistent store for API data |
| kube-scheduler | Assigns unscheduled Pods to suitable nodes |
| kube-controller-manager | Runs controllers, including Deployment and ReplicaSet controllers |
| cloud-controller-manager | Optional cloud integration |
| kubelet | Node agent that ensures assigned Pods run |
| Container runtime | Runs containers, for example containerd |
| kube-proxy | Optional Service traffic implementation |
| CoreDNS / CNI / CSI | DNS, networking and storage integrations |

## Simplified request flow
1. `kubectl` requests a change through the API server.
2. API state is persisted and exposed; controllers reconcile desired state.
3. Scheduler binds an unscheduled Pod to a suitable node.
4. Kubelet on that node starts containers using a runtime.

These are interacting asynchronous loops, not a strictly synchronous pipeline.

## Environment comparison
- **Podman/WSL:** Local Linux container runtime on Windows.
- **kind:** Kubernetes nodes running as containers; control plane and workload roles can share a node.
- **Self-managed:** Operators manage their cluster components.
- **EKS/AKS/GKE:** Providers manage defined control-plane responsibilities; node and workload responsibilities depend on service and mode.

Sources: [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/), [Pods](https://kubernetes.io/docs/concepts/workloads/pods/), [kind](https://kind.sigs.k8s.io/docs/user/quick-start/).

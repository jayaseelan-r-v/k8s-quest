# Interview Q&A

**Pattern:** Question → Direct answer → Explanation.

## Mission 1: Cluster

### Q1. What is a Kubernetes cluster?
**Answer:** A control plane and nodes.  
**Explanation:** Control plane manages API state; nodes run Pods.

### Q2. Scheduler versus kubelet?
**Answer:** Scheduler selects a node; kubelet ensures assigned Pods run.  
**Explanation:** Scheduling and execution are separate.

### Q3. Why is etcd important?
**Answer:** It stores Kubernetes API data.  
**Explanation:** Self-managed clusters need availability and tested recovery.

### Q4. What is kind?
**Answer:** Kubernetes nodes running as local containers.  
**Explanation:** Good for experiments, not identical to production operations.

### Q5. Does managed Kubernetes remove all responsibilities?
**Answer:** No.  
**Explanation:** Workload and node responsibilities depend on provider and mode.

## Mission 2: Pods

### Q1. Pod versus container?
**Answer:** A Pod is a scheduling unit containing one or more containers.  
**Explanation:** Containers share Pod networking.

### Q2. Why did greedy stay Pending?
**Answer:** Its 100-core CPU request exceeded allocatable capacity of eligible nodes.  
**Explanation:** Confirm scheduling failure using `kubectl describe pod greedy` Events.

### Q3. CPU request versus limit?
**Answer:** Requests affect scheduling; limits constrain usage.  
**Explanation:** CPU limits may throttle; oversized requests prevent placement.

### Q4. Bare versus managed Pod?
**Answer:** A bare Pod has no recreating controller; ReplicaSet maintains managed replicas.  
**Explanation:** ReplicaSet creates replacement Pod objects.

### Q5. Pending versus ImagePullBackOff?
**Answer:** Pending is a Pod phase; ImagePullBackOff is a container Waiting reason.  
**Explanation:** Inspect assignment, container status and Events.

**Sources:** [Components](https://kubernetes.io/docs/concepts/overview/components/), [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/).

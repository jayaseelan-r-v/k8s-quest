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

## Mission 3: Deployments and rollbacks

### Q1. What is the Deployment, ReplicaSet and Pod relationship?
**Answer:** A Deployment manages ReplicaSets, and each ReplicaSet maintains matching Pods.  
**Explanation:** Owner references show the chain; controllers reconcile the desired state.

### Q2. Does scaling create a rollout revision?
**Answer:** No, not unless the Pod template changes.  
**Explanation:** In the lab, scaling 3→5→3 retained the ReplicaSet and revision.

### Q3. What do 25% maxSurge and maxUnavailable mean with three replicas?
**Answer:** Surge permits one extra non-terminating Pod; unavailable rounds down to zero.  
**Explanation:** A new available Pod is needed before reducing old available replicas.

### Q4. Does Kubernetes automatically undo a failed rollout?
**Answer:** No.  
**Explanation:** `ProgressDeadlineExceeded` reports lack of progress; rollback needs a separate action or automation.

### Q5. What happens to revision history on rollback?
**Answer:** The restored template becomes a new revision.  
**Explanation:** The observed history changed from 1,2,3,4 to 1,2,4,5 while reusing an existing ReplicaSet.

### Q6. Why was manual ReplicaSet scaling reverted?
**Answer:** The Deployment controller reconciled its owned ReplicaSets to the Deployment's desired state.  
**Explanation:** `ScalingReplicaSet` Events identified `deployment-controller` as the reporter.

### Q7. What survives `--cascade=orphan` on a Deployment?
**Answer:** Its ReplicaSets and Pods remain.  
**Explanation:** ReplicaSets lose their Deployment owner, but Pods remain managed by their ReplicaSets.

### Q8. Can a successful rollout still return HTTP 500 errors?
**Answer:** Yes.  
**Explanation:** A Ready container is not proof of successful application requests. Appropriate readiness checks and traffic monitoring are needed; not tested in Mission 3.

**Sources:** [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/).

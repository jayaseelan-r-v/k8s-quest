# Interview Q&A

## Mission 1
**Q1. What is a Kubernetes cluster?** A control plane and nodes. The control plane manages API state; nodes run Pods.

**Q2. Scheduler versus kubelet?** Scheduler selects a suitable node for an unscheduled Pod; kubelet ensures assigned containers run.

**Q3. Why is etcd important?** It stores Kubernetes API data. Availability and recoverable backups matter for self-managed control planes.

**Q4. What is kind?** A local Kubernetes environment running node containers, useful for testing but not identical to production operations.

**Q5. Does managed Kubernetes remove all responsibilities?** No. Workloads and other responsibilities remain with users depending on provider and node mode.

Practice each answer as definition → mechanism → example → caveat. See [Architecture](../reference/architecture.md).

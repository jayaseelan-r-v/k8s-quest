# Scenario Q&A

## Mission 1: Local cluster recovery
**Scenario 1: `kubectl get nodes` fails after restarting Windows**
- **Evidence:** `podman machine ls`, `podman ps -a`, `kind get clusters`, current context and exact error.
- **Possible causes:** Stopped Podman machine, stopped kind node containers, stale kubeconfig endpoint.
- **Action:** Start only stopped runtime components; inspect endpoint and API health. Do not delete the cluster.
- **Verify:** Expected nodes are Ready and API `/readyz` responds.
- **My reported experience:** I restarted the machine and a stopped node container; exact original logs were not retained.

**Scenario 2: API works, node is NotReady**
- **Evidence:** `kubectl describe node NODE_NAME`, node conditions, events, kubelet/runtime status.
- **Action:** Investigate the reported node condition before restarting services.
- **Verify:** Node becomes Ready and expected workloads recover.

Source: [Debug cluster](https://kubernetes.io/docs/tasks/debug/debug-cluster/).

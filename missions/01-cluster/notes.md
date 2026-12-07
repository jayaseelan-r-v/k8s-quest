# Mission 01: Cluster Architecture

**Status:** Practiced | **Environment:** Windows, WSL, Podman Desktop, kind cluster `quest`.

## My understanding
- A cluster contains a control plane and nodes. Nodes run Pods, which contain one or more application containers.
- The control plane handles API requests, reconciliation and scheduling. The kubelet and container runtime run assigned Pods.
- In my NGINX example: cluster → node → Pod → container → NGINX process.
- kind runs Kubernetes nodes as local containers, which differs operationally from production clusters.

See [Architecture](../../reference/architecture.md).

## What I practiced
1. Installed Podman Desktop and configured its Linux environment using WSL.
2. Created a Podman machine and kind cluster named `quest`.
3. Inspected the local runtime, node containers and Kubernetes connectivity.

## Issue I encountered
After a Windows restart, the Podman machine was stopped and my kind cluster was unavailable. I used `podman machine ls`, started the machine, checked `podman ps -a`, and started a stopped cluster container. I then checked Kubernetes connectivity. The precise original error logs were not retained, so this is a recorded recovery sequence, not a fully proven root-cause analysis.

See [Scenario diagnosis](../../interview/scenarios.md) and [Commands](../../reference/commands.md).

## Key takeaways
- Scheduler assigns a node; kubelet starts and monitors the assigned containers.
- A kind node container is different from a Kubernetes application Pod.
- Check Podman machine, containers and kubeconfig before recreating the cluster.
- Cloud-managed Kubernetes still has user responsibilities.

## Next revision
Explain the request path from `kubectl` to a running Pod without notes. Capture fresh `kubectl get nodes -o wide` and system Pod status as evidence. Progress is tracked only in [progress.json](../../progress.json).

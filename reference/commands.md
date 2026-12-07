# Commands Cheatsheet

## Mission 1: Local cluster
| Task | Command |
|---|---|
| List Podman machines | `podman machine ls` |
| Inspect machine | `podman machine inspect MACHINE_NAME` |
| Start stopped machine | `podman machine start MACHINE_NAME` |
| Check runtime | `podman info` |
| List kind clusters | `kind get clusters` |
| Inspect containers | `podman ps -a` |
| Start stopped kind node container | `podman start CONTAINER_NAME` |
| Current Kubernetes context | `kubectl config current-context` |
| Selected endpoint | `kubectl config view --minify` |
| Cluster endpoints | `kubectl cluster-info` |
| Node status | `kubectl get nodes -o wide` |
| System Pods | `kubectl get pods -n kube-system` |
| API readiness | `kubectl get --raw='/readyz'` |
| Published ports | `podman port CONTAINER_NAME` |

Replace placeholders with actual names. Check runtime → node containers → context/endpoint → cluster health. Do not recreate the cluster as the first response. A stale endpoint may require the documented `kind export kubeconfig --name quest` workflow. Never publish secrets or unredacted kubeconfig.

**Source:** [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/), [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/).

## Mission 2: Pods

| Task | Command | Note |
|---|---|---|
| Check node assignment | `kubectl get pods -o wide` | Inspect NODE. |
| Inspect scheduling Events | `kubectl describe pod greedy` | Read FailedScheduling reason. |
| Apply CPU lab | `kubectl apply -f missions/02-pods/greedy.yaml` | Check context first. |
| Cleanup | `kubectl delete pod greedy` | Only after evidence. |
| Check ownership | `kubectl get pod POD -o jsonpath='{.metadata.ownerReferences}'` | Replace POD. |
| Read logs | `kubectl logs POD` | Container must have started. |
| Read previous logs | `kubectl logs POD --previous` | If previous instance exists. |
| Enter container | `kubectl exec -it POD -- sh` | Container must be running. |

**Source:** [kubectl reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/).

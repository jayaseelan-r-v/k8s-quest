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

## Mission 3: Deployments and rollbacks

| Task | Command | Note |
|---|---|---|
| Apply manifest | `kubectl apply -f missions/03-deployments/chefs.yaml` | Run from repo root; check context first. |
| Inspect resources | `kubectl get deploy,rs,pods -l app=chefs` | Comma-separated types, no spaces. |
| Check ownership | `kubectl get rs -l app=chefs -o custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].name` | Also inspect Pod ownerReferences. |
| Scale Deployment | `kubectl scale deploy/chefs --replicas=5` | No new revision from scaling alone. |
| Update image | `kubectl set image deploy/chefs nginx=nginx:1.27-alpine` | Changes Pod template. |
| Watch Pods | `kubectl get pods -l app=chefs -w` | Stop with Ctrl+C; watch one resource type. |
| Rollout status | `kubectl rollout status deploy/chefs --timeout=60s` | Timeout does not trigger rollback. |
| Rollout history | `kubectl rollout history deploy/chefs` | Use `--revision=N` for details. |
| Explicit rollback | `kubectl rollout undo deploy/chefs --to-revision=N` | Choose a verified target revision. |
| Inspect conditions | `kubectl describe deploy chefs` | Check Progressing and Events. |
| Event reporters | `kubectl get events -o wide` | Events are aggregated and expire. |
| Orphan children | `kubectl delete deploy chefs --cascade=orphan` | Destructive lab action; avoid without planning. |
| Default rollback | `kubectl rollout undo deploy/chefs` | Restores the previous available revision; inspect the target first. |
| Inspect Pods and images | `kubectl get pods -l app=chefs -o wide` | Inspect Pod placement and status; use describe/YAML for image details. |
| Inspect Pod failure | `kubectl describe pod POD_NAME` | Check container state and Events; replace POD_NAME. |
| Normal Deployment deletion | `kubectl delete deploy chefs` | Destructive; dependent resources are normally garbage-collected. |
| Delete ReplicaSet | `kubectl delete rs REPLICASET_NAME` | Destructive; verify the exact resource and ownership first. |

**Source:** [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/).

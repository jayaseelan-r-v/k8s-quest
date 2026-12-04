Learning and Understanding

\---------------------------------------------------------------

Situation:

Intentionally requested more CPU than the node could provide.



Task:

Configure greedy.yaml with a CPU request of 100 (100 CPU cores).



Action:

Applied the manifest using kubectl apply -f greedy.yaml.



Result:

The Pod remained in Pending because no suitable node had sufficient allocatable CPU.



Root cause:

The scheduler could not satisfy the Pod's CPU resource request.

\-------------------------------------------------------------------

\-------------------------------------------------------------------

How Kubernetes processes this:

1. kubectl submits the Pod definition to the API server.

2\. API server validates and stores the Pod object in etcd.

3\. Scheduler identifies the unscheduled Pod.

4\. Scheduler evaluates available nodes against the Pod's resource requests and scheduling constraints.

5\. Scheduling fails because the requested CPU exceeds the available allocatable resources.

6\. Pod remains Pending, with no node assigned.

\------------------------------------------------------------------

\------------------------------------------------------------------

Useful Commands:

kubectl get pods -o wide

kubectl describe pod greedy #greedy is <pod\_name>

\--------------------------------------------------------------------

\--------------------------------------------------------------------

Takeaway:

A Pod remains in Pending when Kubernetes cannot complete its scheduling or initialization.



In this experiment, the Pod requested 100 CPU cores, exceeding the node's available allocatable CPU resources. The Kubernetes scheduler could not find a suitable node, so the Pod remained in Pending with no node assigned.

\--------------------------------------------------------------------


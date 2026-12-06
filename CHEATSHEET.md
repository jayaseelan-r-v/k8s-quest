\# Cheat sheet



\## Mission 1: Cluster

\- Control plane: API server, etcd, scheduler, controller-manager, cloud-controller-manager

\- Node: kubelet, kube-proxy, container runtime. Add-ons: CoreDNS, CNI

\- Debug a hang: context, is the cluster running, /readyz, port mapping



\## Mission 2: Pods

\- Bare pod has no owner and is not recreated; Deployment pods are owned by a ReplicaSet

\- Pending + Node none = scheduler. Pending + Node set = kubelet/image

\- Debug order: get -o wide, describe, logs, exec


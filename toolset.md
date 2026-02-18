https://kubernetes.io/docs/tasks/tools/
# kubectl
the command line util to talk to your cluster.
# kubeadm
the command to bootstrap the cluster.
# Kind
[kind](https://kind.sigs.k8s.io/) lets you run Kubernetes on your local computer.
- This tool requires that you have either [Docker](https://www.docker.com/) or [Podman](https://podman.io/) installed.
- Kind is an acronym for `Kubernetes in Docker`
# minikube
[minikube](https://minikube.sigs.k8s.io/) is a tool that lets you run Kubernetes locally. 
- minikube runs an all-in-one or a multi-node local Kubernetes cluster on your personal computer
- Like #kind but with less support in rootless Podman

# kubelet
> Kubelet is the primary node agent for launching and monitoring containers.
the component that runs on all of the machines in your cluster and does things like starting pods and containers.
- the systemd service
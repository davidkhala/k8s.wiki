暴露服务的方式通常有三种 LoadBalancer Service、ExternalName、NodePort Service，以及 Ingress。

What is the different between k8s Ingress object and k8s Service
- NodePort, ClusterIP, or LoadBalancer are of k8s Service type

# ClusterIP Service
ClusterIP 服务是 Kubernetes 的默认服务。
- 集群内的其它应用都可以访问该服务。
- 集群外部无法访问, 除非启用 Kubernetes 的 proxy 模式（开发场景）
# NodePort Service
在所有Node(e.g.BM)上开放一个特定端口，任何发送到该端口的流量都被转发到对应服务。
- NodePort 服务是引导外部流量到你的服务的最原始方式。



# Ingress
An ingress lets us route traffic **from outside the cluster** to services inside the cluster. 
- Typically, the ingress works as a single point of entry for all incoming traffic.
- A Kubernetes Ingress is not a type of Service.
- Ingress will use a NodePort or LoadBalancer service to expose itself to the world so it can act as that proxy.??

## Ingress Controller
An Ingress Controller in your cluster watches for Ingress resources, and attempts to update the server side configuration according to the rules specified in the Ingress.
- The ingress controller is the application that is deployed to implement those traffic routing rules.
- k8s does not include an ingress controller by default

[Polular vendor](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [nginx ingress controller](https://www.nginx.com/products/nginx-ingress-controller/)
- Istio




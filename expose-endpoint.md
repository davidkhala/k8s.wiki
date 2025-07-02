暴露服务的方式通常有三种 LoadBalancer Service、ExternalName、NodePort Service，以及 Ingress。

What is the different between k8s Ingress object and k8s Service
- NodePort, ClusterIP, or LoadBalancer are of k8s Service type

# ?External IPs

    Purpose: Manually assign an external IP to a service.

    How: Admins configure externalIPs in the service spec.

    Use Case: When you need a fixed IP but don’t want to use a LoadBalancer.

# ClusterIP Service
ClusterIP 服务是 Kubernetes 的默认服务。
- 集群内的其它应用都可以访问该服务。
- 集群外部无法访问, 除非启用 Kubernetes 的 proxy 模式（开发场景）
# NodePort Service
在所有Node(e.g.BM)上开放一个特定端口，任何发送到该端口的流量都被转发到对应服务。
- NodePort 服务是引导外部流量到你的服务的最原始方式。
![](https://pic3.zhimg.com/80/v2-60b700aee51449bc1547c0313628e03a_720w.webp)

Drawback
- 每个端口只能是一种服务
- 端口范围只能是 30000-32767
- 不能处理Node IP address 变化的情况

场景：dev only
- 非在生产环境
- 运行的服务不要求一直可用

# LoadBalancer Service
暴露服务的默认方式
- 所有通往你指定的端口的流量都会被转发到对应的服务。没有过滤条件，没有路由
- 是一种network load balancer，不是app load balancer
- external load balancers can **exist outside of the Kubernetes cluster**.

# Ingress
An ingress lets us route traffic **from outside the cluster** to services inside the cluster. 

- Typically, the ingress works as a single point of entry for all incoming traffic.
- A Kubernetes Ingress is not a type of Service.
Powerful and complex
- Ingress can routes to a NodePort or LoadBalancer service??
- 它可以为你的服务自动提供 SSL 证书。
- 用于使用同一个 IP 暴露多个服务



## Ingress Controller
An Ingress Controller in your cluster watches for Ingress resources, and attempts to update the server side configuration according to the rules specified in the Ingress.
- The ingress controller is the application that is deployed to implement those traffic routing rules.
- k8s does not include an ingress controller by default

[Polular vendor](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [nginx ingress controller](https://www.nginx.com/products/nginx-ingress-controller/)
- Istio




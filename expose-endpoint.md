暴露服务的方式通常有三种 LoadBalancer Service、ExternalName、NodePort Service，以及 Ingress。

What is the different between k8s Ingress object and k8s Service
- NodePort, ClusterIP, or LoadBalancer are of k8s Service type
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




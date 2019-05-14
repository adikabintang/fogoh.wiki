# How we do that
## Node labeling
Every node has a label corresponding to the machine type. In this case:
- Machine: Raspberry Pi, label: `machinetype=raspberry`
- Machine: Intel FRD, label: `machinetype=intelfog`

## Deployment
Some applications are meant to run only on a certain machine. For example, the object recognition service requires heavy computation. As a result, it should run on Intel FRD. There are two approaches to make sure that this service runs on a specified machine: NodeAffinity [[link](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/)] or requesting CPU and memory [[link](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/memory-default-namespace/)].

NodeAffinity is straightforward: we specify the application deployment to be deployed on machines with a certain label. Requesting CPU and memory might not be that simple: it will be deployed on machines which have the available CPU and memory left.

In this project, we currently use the NodeAffinity.

# Kubernetes Notes
## Disable swap
Guides:
- https://docs.platform9.com/support/disabling-swap-kubernetes-node/ 
- https://unix.stackexchange.com/questions/224156/how-to-safely-turn-off-swap-permanently-and-reclaim-the-space-on-debian-jessie

## List of basic and useful kubernetes command
```
kubectl get pods -o wide
kubectl get nodes
kubectl get svc
kubectl describe [pods/svc/other resources] [resource name]
kubectl logs [pod name]
kubectl apply -f [file name]
```

## Useful articles
- How to access kubernetes from outside world [link](https://gardener.cloud/050-tutorials/content/howto/service-access/)
- Kubernetes 'how to do that?' [link](https://runnable.com/blog/kubernetes-how-do-i-do-that)


# Kubernetes
## Disbable swap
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


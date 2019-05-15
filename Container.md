# Multiarch articles
- Cross-building and multiarch manifest [link](https://lobradov.github.io/Building-docker-multiarch-images/)
- Multiarch manifest [link](https://medium.com/@bamnet/building-multiarch-docker-images-8a70002b3476)
- Cross-building and multiarch [link](https://www.ecliptik.com/Cross-Building-and-Running-Multi-Arch-Docker-Images/)

# About Docker Manifest and Multiarch
What is "docker manifest"?
- Answer: [here](https://stackoverflow.com/questions/47006220/what-is-a-container-manifest)

A more detailed article on docker multiarch and manifest list is [here](https://blog.docker.com/2017/11/multi-arch-all-the-things/) 

# Containerd?
This project uses lightweight Kubernetes or k3s. One of the differences between the standard kubernetes and k3s is k3s uses containerd as the default container runtime. 

What's the difference? Answer: [here](https://www.reddit.com/r/docker/comments/bf9vj8/difference_between_containerd_and_docker_runtime/)

Containerd provides the subset features of docker (which makes it lighter than docker). For example, it does not have network management. Hence, we cannot create a swarm with containerd. In kubernetes, network management is provided by network plugins/CNI. So we don't need it.


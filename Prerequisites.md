The ADES functions are designed to perform the processing and chaining function on a [Kubernetes](https://kubernetes.io) cluster.


# Setting up a local kubernetes cluster

This guide describes how to setup a [Minikube]( https://kubernetes.io/docs/tasks/tools/install-minikube/) server. This kind of deployment is intented for local development and testing purposes.

## Install Minikube

To install minikube, execute the following shell script

```shell script
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64 && chmod +x minikube
sudo mkdir -p /usr/local/bin/
sudo install minikube /usr/local/bin/
```

For further information please refer to https://kubernetes.io/docs/tasks/tools/install-minikube/

Run the following command to start up a local Kubernetes cluster

```sh
minikube start
```

```text
😄  minikube v1.11.0 on Ubuntu 19.10
✨  Automatically selected the docker driver
👍  Starting control plane node minikube in cluster minikube
🚜  Pulling base image ...
💾  Downloading Kubernetes v1.18.3 preload ...
    > preloaded-images-k8s-v3-v1.18.3-docker-overlay2-amd64.tar.lz4: 526.01 MiB
🔥  Creating docker container (CPUs=2, Memory=3900MB) ...
🐳  Preparing Kubernetes v1.18.3 on Docker 19.03.2 ...
    ▪ kubeadm.pod-network-cidr=10.244.0.0/16
🔎  Verifying Kubernetes components...
🌟  Enabled addons: default-storageclass, storage-provisioner
🏄  Done! kubectl is now configured to use "minikube"
```

Once minikube start finishes, run the command below to check the status of the cluster:

```sh
minikube status
```

If your cluster is running, the output from minikube status should be similar to:

```text
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

## Install kubectl
  
To install kubectl execute the following commands:

```sh
curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
```

Start the proxy to the Kubernetes API server:

```sh
kubectl proxy --port=8080 &
```

For further information about the kubernetes proxy, please refer to https://kubernetes.io/docs/tasks/access-kubernetes-api/http-proxy-access-api/
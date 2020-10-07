# Minikube Setup Guide

This section describes setp by setp how to install and configure a local [Kubernetes](https://kubernetes.io) cluster using [Minikube](https://github.com/kubernetes/minikube).

This kind of deployment is intented for local development and testing purposes.

## 1. Install Minikube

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

## 2. Install kubectl
  
To install kubectl execute the following commands:

```sh
curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
```

## 3. Create an user for the ADES in Kubernetes

Now we have a kubernetes instance running properly, we will create a user and a role dedicated for the ADES.

> ⚠️ We assume we are in a development environement and we create a user `ades` **without credentials** on Minikube with all the authorization needed. In production, consider setting proper credentials.

Create the role and the binding to the user

```console
kubectl apply -f kubernetes/ades-role.yaml
kubectl apply -f kubernetes/ades-rolebinding.yaml
```

## 4. Create the Kubernetes context for the ADES

Finally, we will create a kubernetes configuration file with all the infromation necessary for the ADES to access the processing cluster.

First, let's view our current minikube config:

```console
kubectl config view --context=minikube --minify
```

you should have something similar to

```yaml
apiVersion: v1
clusters:
- cluster:
    certificate-authority: /home/test/.minikube/ca.crt
    server: https://172.17.0.2:8443
  name: minikube
contexts:
- context:
    cluster: minikube
    user: minikube
  name: minikube
current-context: minikube
kind: Config
preferences: {}
users:
- name: minikube
  user:
    client-certificate: /home/test/.minikube/profiles/minikube/client.crt
    client-key: /home/test/.minikube/profiles/minikube/client.key
```

**Using the same cluster parameters as in the minikube config**, save the ades context in a self contained file

```console
kubectl config --kubeconfig=config/kubeconfig set-cluster minikube --server=https://172.17.0.3:8443 --embed-certs --certificate-authority=/home/test/.minikube/ca.crt
```

> ⚠️ Note that the `--server` and `--certificate-authority` must correspond to you minikube installation. Replace values accordingly!


let's now add the user and creds

```console
kubectl config --kubeconfig=config/kubeconfig set-credentials ades
kubectl config --kubeconfig=config/kubeconfig set-context ades-context --cluster=minikube --namespace eoepca --user ades
```

That's it, our minikube cluster is now ready for accepting ADES processing jobs.

> ⏭️ Next step: [Deploy and Configure the ADES](Deploy-And-Configure-the-ADES)
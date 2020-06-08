The ADES functions are designed to perform the processing and chaining function on a [Kubernetes](https://kubernetes.io) cluster using the [ARGO workflow](https://argoproj.github.io/) extension. Argo is a robust workflow engine for Kubernetes that enables the implementation of each step in a workflow as a container. It provides simple, flexible mechanisms for specifying constraints between the steps in a workflow and artifact management for linking the output of any step as an input to subsequent steps.

# Setting up a local kubernetes cluster

This guide describes how to setup ARGO with a [Minikube]( https://kubernetes.io/docs/tasks/tools/install-minikube/) server. This kind of deployment is intented for local development and testing purposes. We ask you to refer to the proper documentation for a production environment

- https://argoproj.github.io/docs/argo/getting-started.html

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

## Argo Workflow

This section describe how to enable Argo Workflows in Kubernetes

```sh
kubectl create namespace argo
kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo/stable/manifests/install.yaml
```

Grant the default ServiceAccount admin privileges (i.e., we will bind the admin Role to the default ServiceAccount of the current namespace):

```sh
kubectl create rolebinding default-admin --clusterrole=admin --serviceaccount=default:default
```

For further information about ARGO workflow, please refer to https://argoproj.github.io/docs/argo/getting-started.html

Start argo server port forwarding

```sh
kubectl -n argo port-forward deployment/argo-server 2746:2746 &
```

## Kubernetes Persistent Volume

When processing workflows, kubernetes must share a workspace among the various nodes of the workflow, a common filesystem. For this application we will use [Kubernetes Persistent Volume and Persistent Volume Claim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).

In order to create one, create a file **eoepca-pv-and-pvc.yaml** with the following content:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: eoepca-pv
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: standard
  hostPath:
    path: "/mnt/data"

---

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: eoepca-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 3Gi
```

run the following  command:

```sh
 kubectl create -f eoepca-pv-and-pvc.yaml
```

## Kubernetes Secret Environmental Variables

When processing a workflow, the ADES must stage-out the results of the processing workflow. It consists in storing the results of the processing job in an external Resource manager. For the moment, we use Nextcloud providing with a Webdav interface which is an extension of the HTTP protocol that allows clients to perform authoring operations.
In order to keep the credentials to the external storage hidden, we are using Kubernetes "Secret" environmental variables. For further infomation please refer to Kubernetes officiale guide (https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/).

To store your credentials into Kubernetes secret environmental variables please execute the following commands:

- Use a base64 encoding tool to convert your username and password to a base64 representation.

```sh
echo -n 'user123' | base64
echo -n '39528$vdg7Jb' | base64
```

The output shows that the base-64 representation of your username and password.

- Create Kubernetes secret configuration secret.yaml

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: eoepcawebdavsecret
type: Opaque
data:
  username: ZW9lcGNhLWRlbW8tc3R
  password: VWZqaDEwe
```

- Create the Kubernetes secret using the following command:

```sh
kubectl create -f secret.yaml
```



This section describes setp by setp how to install and configure a local [Kubernetes](https://kubernetes.io) cluster using [Minikube](https://github.com/kubernetes/minikube).

This kind of deployment is intented for local development and testing purposes. We ask you to refer to the Kubernetes documentation for a production environment

- https://kubernetes.io/docs/setup/production-environment

## 1. Install Minikube

To install minikube, execute the following shell script

```shell script
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

For further information please refer to https://minikube.sigs.k8s.io/docs/start/

Run the following command to start up a local Kubernetes cluster

```sh
minikube start
```

```text
😄  minikube v1.23.2 on Ubuntu 20.04 (kvm/amd64)
✨  Automatically selected the docker driver. Other choices: none, ssh
👍  Starting control plane node minikube in cluster minikube
🚜  Pulling base image ...
🔥  Creating docker container (CPUs=2, Memory=2200MB) ...
🐳  Preparing Kubernetes v1.22.2 on Docker 20.10.8 ...
    ▪ Generating certificates and keys ...
    ▪ Booting up control plane ...
    ▪ Configuring RBAC rules ...
🔎  Verifying Kubernetes components...
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
🌟  Enabled addons: storage-provisioner, default-storageclass
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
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

## 3. Install helm

To install helm execute the following commands:

```sh
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

## 3. Create a user for the ADES in Kubernetes

Now we have a kubernetes instance running properly, we will create a user and a role dedicated for the ADES in the cluster.

> ⚠️ We assume we are in a development environement and we create a service account `ades`  on Minikube with cluster admin role. In production, consider setting proper credentials and roles.

Create ADES service account and get the token

```console
kubectl create serviceaccount ades
TOKENNAME=`kubectl -n eoepca get serviceaccount/ades -o jsonpath='{.secrets[0].name}'`
TOKEN=`kubectl -n eoepca get secret $TOKENNAME -o jsonpath='{.data.token}' | base64 -d`
```

Create the ades cluster role binding

```console
kubectl create clusterrolebinding ades-cluster-admin --clusterrole=cluster-admin --serviceaccount=eoepca:ades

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

Save the user information and token in the kube config and set the current context

```console
kubectl config set-context ades-context --kubeconfig=config/kubeconfig --cluster=minikube --namespace eoepca --user ades
kubectl config set-credentials ades --kubeconfig=config/kubeconfig  --token=$TOKEN
kubectl config use-context ades-context --kubeconfig=config/kubeconfig
```

We have created the kube config file `config/kubeconfig` that will be deployed with the ADES.

That's it, our minikube cluster is now ready for accepting ADES processing jobs.

> ⏭️ Next step: [Deploy and Configure the ADES](Deploy-And-Configure-the-ADES)
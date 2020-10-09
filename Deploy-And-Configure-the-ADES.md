# Deploy and Configure the ADES

In this section, we will start the ADES container and check that it is ready to accept requests.

## Prepare the configuration file for the ADES

a sample configuration file is available in the `config/` folder: `ades-config.env.sample`

Copy this file

```console
cp config/ades-config.env.sample config/ades-config.env
```

edit the copied file setting the variables

```bash
# this is already set to the volume configured in the docker file
KUBECONFIG=/var/etc/ades/kubeconfig
# This is the resource manager endpoint of the catalog used for processing results publication (must be base64 encoded)
CATALOG_ENDPOINT=http://catalog.example.com/eoepca
# catalog username (must be base64 encoded)
CATALOG_USERNAME=mycatusername
# catalog password (must be base64 encoded)
CATALOG_APIKEY=mycatapikey
# This is the resource manager endpoint of the store used for processing results persistent storage (WebDAV) (must be base64 encoded)
STORAGE_HOST=store.example.com
# store username (must be base64 encoded)
STORAGE_USERNAME=mystoreusername
# store password (may be base64 encoded)
STORAGE_APIKEY=mystoreapikey
# kubernetes storage class to be used for provisioning volumes. Must be a persistent volume claim compliant (glusterfs-storage)
STORAGE_CLASS=standard
# Size of the Kubernetes Volumes in gigabytes
VOLUME_SIZE=4
```

## Deploy the ADES

This repository contains 2 deployment options:

<!-- no toc -->
* [A. Deploy using Docker (docker-compose)](#a-deploy-using-docker-docker-compose)
* [B. Deploy using Kubernetes](#b-deploy-using-kubernetes)

### A. Deploy using Docker (docker-compose)

> ⚠️ You must have a docker engine running and docker-compose installed

The docker compose starts the ades with the necessary networks settings

```console
docker-compose -f docker-compose.yml --env-file config/ades-config.env up
```

Some logs display information about the subcomponents started.

```console
Creating network "eoepcanetwork" with driver "bridge"
Creating ades ... done
Attaching to ades
ades    | Starting workflow executor...
ades    | INFO:     Started server process [14]
ades    | INFO:     Waiting for application startup.
ades    | INFO:     Application startup complete.
ades    | INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
ades    | Workflow executor started
ades    | Starting WPS ZOO. Listening for request...
ades    | AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.20.0.2. Set the 'ServerName' directive globally to suppress this message
```

If the deployment is successful, you should be able to get the ADES landing page at http://127.0.0.1:8888 

## B. Deploy using Kubernetes

### Create a dedicated namespace for the ADES

This namespace will be reserved for the operation of the ADES in order to separate the ADES proper execution from its processings on kubernetes.

```console
kubectl create namespace eoepca
```

### Create a configmap for the ADES configuration

In Kubernetes, the ADES configuration is stored in a configmap.

Let's create it from the `ades-config.env`

```console
kubectl create configmap ades-config --namespace=eoepca --from-env-file=config/ades-config.env
```

### Create volume for config

```console
kubectl apply -f kubernetes/ades-config-pv.yaml --namespace=eoepca
kubectl apply -f kubernetes/ades-config-pv-claim.yaml --namespace=eoepca
```

### Create volume for persistent data

Those volumes will keep the user data of the WPS Service and the processing services deployed persistent over ADES deployments

```console
kubectl apply -f kubernetes/ades-user-data-pv.yaml --namespace=eoepca
kubectl apply -f kubernetes/ades-user-data-pv-claim.yaml --namespace=eoepca
kubectl apply -f kubernetes/ades-processing-services-pv.yaml --namespace=eoepca
kubectl apply -f kubernetes/ades-processing-services-pv-claim.yaml --namespace=eoepca
```

### Create an ADES Deployment and Service

A deployment is ready for the ADES in the `kubernetes/` folder

```console
kubectl apply --namespace=eoepca -f kubernetes/ades-deployment.yaml
```

If everything went successfully, you should have

```console
Name:         ades-deployment-b98555c57-thklc
Namespace:    eoepca
Priority:     0
Node:         minikube/172.17.0.2
Start Time:   Tue, 06 Oct 2020 21:08:30 +0200
Labels:       app=ades
              pod-template-hash=b98555c57
Annotations:  <none>
Status:       Running
IP:           172.18.0.3
IPs:
  IP:           172.18.0.3
Controlled By:  ReplicaSet/ades-deployment-b98555c57
Containers:
  ades:
    Container ID:   docker://b9921898ed5222047fe535c374acb627188173d05b00c15888e3900d6660462e
    Image:          eoepca/proc-ades:latest
    Image ID:       docker-pullable://eoepca/proc-ades@sha256:e4cefdeea9a9bc7a9d5f7937a57721eb0a6a2df9c3237bd1cca155937ec3d308
    Port:           80/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Tue, 06 Oct 2020 21:08:31 +0200
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:                2
      ephemeral-storage:  5Gi
      memory:             4Gi
    Requests:
      cpu:                1
      ephemeral-storage:  2Gi
      memory:             2Gi
    Environment Variables from:
      ades-config  ConfigMap  Optional: false
    Environment:   <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from default-token-shwvd (ro)
Conditions:
  Type              Status
  Initialized       True 
  Ready             True 
  ContainersReady   True 
  PodScheduled      True 
Volumes:
  default-token-shwvd:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  default-token-shwvd
    Optional:    false
QoS Class:       Burstable
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute for 300s
                 node.kubernetes.io/unreachable:NoExecute for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  7s    default-scheduler  Successfully assigned eoepca/ades-deployment-b98555c57-thklc to minikube
  Normal  Pulled     7s    kubelet, minikube  Container image "eoepca/proc-ades:latest" already present on machine
  Normal  Created    6s    kubelet, minikube  Created container ades
  Normal  Started    6s    kubelet, minikube  Started container ades
  ```

Now we have to copy the kubeconfig file to the pod running the ADES

```console
$ kubectl get pod
NAME                               READY   STATUS    RESTARTS   AGE
ades-deployment-675fcd798f-7v8zq   1/1     Running   0          50s
```

Using the pod name listed, copy the kubeconfig file

```console
kubectl cp ./config/kubeconfig ades-deployment-675fcd798f-7v8zq:/var/etc/ades/
```

Now the volume contains the config necessary for the ADES to contact kubernetes

A service is ready for the ADES in the `kubernetes/` folder

```console
kubectl apply --namespace=eoepca -f kubernetes/ades-service.yaml
```

Check that service is available

```console
kubectl get service ades --namespace eoepca
```

and you should get something like

```console
NAME   TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
ades   NodePort   10.99.254.201   <none>        80:32100/TCP   10s
```

Your service is available at port 32100 of the node

> 💡 if you are running `minikube`, you can request directly the ades service with
> 
> ```console
> $ minikube service ades --namespace eoepca
> |-----------|------|-------------|-------------------------|
> | NAMESPACE | NAME | TARGET PORT |           URL           |
> |-----------|------|-------------|-------------------------|
> | eoepca    | ades | http/80     | http://172.17.0.2:32587 |
> |-----------|------|-------------|-------------------------|
> 🎉  Opening service eoepca/ades in default browser...
> ```

> ⏭️ Next step: [Deploy an Application](Deploy-an-application)
In this section, we will start the ADES container and check that it is ready to accept requests.
We use the [Helm](https://helm.sh/) charts for deploying the ADES.
Be sure tou have helm tool v3 installed properly or install it following [this guide](https://helm.sh/docs/intro/install/)

## Create a dedicated namespace for the ADES

This namespace will be reserved for the operation of the ADES in order to separate the ADES proper execution from its processings job on kubernetes.

For instance, let's create namespace `eoepca`

```console
kubectl create namespace eoepca
```

## Deploy using Helm

The ADES is "installed" via helm specifying an optional "release name".

for instance, we will install the ADES with the name `ades`

```console
$ helm install --name ades . --namespace eoepca
...
  rules:
    - host: "ades.eoepca.com"
      http:
        paths:
          - path: /
            backend:
              serviceName: ades
              servicePort: 80

NOTES:
1. Get the application URL by running these commands:
  https://ades.eoepca.com/
```

> 💡 detailed information of all the chart parameter is available 
> in the [ADES chart README](../blob/develop/charts/ades/README.md)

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
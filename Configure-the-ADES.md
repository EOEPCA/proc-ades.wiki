# Configure the ADES
In this section, we will start the ADES configuration and check that it is ready to accept requests.
Proc ADES configuration is stored in a Kubernetes configmap. The file to deploy it can be found in `openshift/007-deploy/005-config-ades.yaml` and is as following

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ades-internal-config
  labels:
    app: ades-internal
data:
  CATALOG_ENDPOINT: xxxxx
  CATALOG_USERNAME: xxxxxxx
  CATALOG_APIKEY: xxxxx
  STORAGE_HOST: xxxxx
  STORAGE_USERNAME: xxxxx
  STORAGE_APIKEY: xxxxxxxxxxx
  STORAGE_CLASS: glusterfs-storage
  VOLUME_SIZE: 4

```
* **CATALOG_ENDPOINT** is the resource manager endpoint. This value must be encoded using base64
* **CATALOG_USERNAME** and CATALOG_APIKEY are the resource manager credentials. These value must be encoded using base64
* **STORAGE_HOST** is the storage manager endpoint. This value must be encoded using base64
* **STORAGE_USERNAME** and STORAGE_APIKEY are the storage manager credentials. These value must be encoded using base64
* **STORAGE_CLASS** is the type of filesystem used to mount the Kubernetes Volumes
* **VOLUME_SIZE** is the size of the Kubernetes Volumes in gigabytes

Use a base64 encoding tool to convert to a base64 representation. For example:
```sh
echo -n 'user123' | base64
echo -n '39528$vdg7Jb' | base64
```

Customize the configmap and deploy it using the following command:

```sh
kubectl create --namespace=eoepca -f openshift/007-deploy/005-config-ades.yaml
```

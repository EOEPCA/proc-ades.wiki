# Getting started ⚡️

* ▶️ [ADES Preparation (this page)](#ades-preparation)
* ⏬ [Deploy and Configure the ADES](Deploy-And-Configure-the-ADES.md)
* ⏬ [Connecting the ADES](Connecting-the-ADES.md)
* ⏬ [Deploy an Application](Deploy-an-application.md)
* ⏬ [Submit a Processing Job](Submit-a-Processing-Job.md)

# ADES Preparation

### Container

The ADES is the main compoenent to deploy.
The ADES is is packaged and delivered as a [Docker](https://docker.com) container.

You can either

👷‍♀️ [Build and deploy your own ADES](Building-ADES)

or

🚢 Use the [latest release version](https://github.com/EOEPCA/proc-ades/releases) available on Docker Hub as [eoepca/proc-ades:latest](https://hub.docker.com/r/eoepca/proc-ades)

In this guide, we assume using a locally packaged ADES so we will refer to `proc-ades:latest` as the docker image. Please substitute with your image tag.

### Setup Processing Cluster

The ADES is the WPS front-end and the workflow executor back-end but it uses a cluster to submit the workflow for the actual execution.
The ADES currently supports **Kubernetes API** to provision virtual machine (aka **pods**) for the processing execution.

The present guide assumes you have a Kubernetes cluster configured and running to use properly ADES processing functionnalities.
If you already have a Kubernetes cluster ready, go directly to the next section for configuring the ADES

If you do not have a kubernetes cluster, please follow the [Minikube Setup Guide](Minikube-Setup-Guide) for installing and configuring a [Minikube](https://github.com/kubernetes/minikube) cluster locally.

> ⏭️ Next step: [Deploy and Configure the ADES](Deploy-And-Configure-the-ADES.md)

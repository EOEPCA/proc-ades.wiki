Welcome to the ADES wiki page.

# Getting started ⚡️

## ADES docker image

The ADES is is packaged and delivered as a [Docker](https://docker.com) container.

You can either

👷‍♀️ [Build your own docker image from source code](Building-ADES-Container)

or

🚢 Use the [latest release version](https://github.com/EOEPCA/proc-ades/releases) available on Docker Hub as [eoepca/proc-ades:latest](https://hub.docker.com/r/eoepca/proc-ades)

In this guide, we assume using a locally packaged ADES so we will refer to `proc-ades:latest` as the docker image. Please substitute with your image tag.

## ARGO Kubernetes backend

It is necessary to have a Kubernetes cluster with ARGO already configured and running to use properly ADES processing functionnalities.
More information and a setup guide with [Minikube](https://github.com/kubernetes/minikube) is available in the wiki page dedicated to [ARGO Kubernetes](ARGO-Kubernetes)

## Run the ADES and start processing !

Go to [Running ADES](Running-ADES) to start with processing services!

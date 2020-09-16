The ADES software source present in this repository is built using docker images to complete properly the integration of the different software components.

This guide will guide you through a step by step procedure to build a local image of the ADES to start it up and having it running locally on Kubernetes. Before setting up a proc ades pod instance, please refer to the [Prerequisites]([Prerequisites) subsection to check if you have all the needed prerequisites.

# Building the docker image using Travis CI

Once you have added the project to Travis Continuous Integration platform, execute the following instructions:

1. Go to [proc-ades Travis job page.](https://travis-ci.com/github/EOEPCA/proc-ades)

2. Click the drobdown menu button "More Options" and then select "Trigger a build". Once Travis will have finished building the project, you will be ready to deploy it on Kubernetes

# Deploy Proc ADES on Kubernetes

1. Clone the develop branch of proc-ades repository

    ```sh
    git clone https://github.com/EOEPCA/proc-ades.git -b develop
    cd proc-ades
    ```
  

2. Using the Kubernetes command line client kubectl create a namespace. For this example we will call it eoepca
      
    ```sh
     kubectl create namespace eoepca
    ```

3.  To deploy the Proc ADES platform onto Kubernetes, execute the kubernetes manifest `openshift/007-deploy/007-deploy-proc-ades-wps.yaml`

    ```sh
     kubectl create --namespace=eoepca -f openshift/007-deploy/007-deploy-proc-ades-wps.yaml
    ```

This last step will deploy a proc-ades pod that will expose a WPS interface for deploying wps services and executing job.

To configure the Proc-ADES please refer to the [Configure the ADES section](Configure-the-ADES).
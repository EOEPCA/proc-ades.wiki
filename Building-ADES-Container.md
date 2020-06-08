The ADES software source present in this repository is built using docker images to complete properly the integration of the different software components.

This guide will guide you through a step by step procedure to build a local image of the ADES to start it up and having it running locally. In order to build a container image and run it, we use [Docker](https://docker.com).

# Install Docker

This step describes how to install and configure [Docker on linux Centos-7](https://docs.docker.com/engine/install/centos/). If you already have docker installed, you can skip this step.

```sh
sudo yum install -y docker-ce docker-ce-cli containerd.io
sudo systemctl start docker
```

# Building from source using docker

The repository include a script to built the software from source.

1. Get into Linux terminal

2. Clone the repository

    ```sh
    git clone https://github.com/EOEPCA/proc-ades.git
    ```

3. Change local directory

    ```sh
    cd proc-ades
    ```

4. Build application

    ```sh
    ./scripts/build.sh
    ```

Basically, the last step will pull from the EOEPCA docker hub repository an image to start a container with all the tools to build another docker image with the ADES ready to run.
At the end, the script shall have created a Docker images:

```text
eoepca-ades-core:1.0
proc-comm-zoo:1.0
```

the image `eoepca-ades-core:1.0` is the built ADES.

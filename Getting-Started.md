The ADES software source present in this repository is built using docker images to complete properly the integration of the different software components.

This guide will guide you through a step by step procedure to build a local image of the ADES to start it up and having it running locally. In order to build a container image and run it, we use [Docker](https://docker.com).

### Install Docker

This step describes how to install and configure [Docker on linux Centos-7](https://docs.docker.com/engine/install/centos/). If you already have docker installed, you can skip this step.

```sh
sudo yum install -y docker-ce docker-ce-cli containerd.io
sudo systemctl start docker
```


## Installation Using Docker
### Install nvidia-docker
- [docker installation](https://docs.docker.com/engine/installation/linux/ubuntulinux/)
- [nvidia docker ](https://github.com/NVIDIA/nvidia-docker/wiki/Installation)
- [nvidia docker deb package](https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.0-rc.3/nvidia-docker_1.0.0.rc.3-1_amd64.deb)

### Special setting for TitanX servers
The TitanX servers uses Ubuntu 16.04 OS. The docker image lives in `/var/lib/docker`, but the `/var` partition is too small to fit in our docker images. The `/usr` is relatively large. So we need to change the image storage to `/usr`. 

- stop docker service
- copy docker directory to /usr/local/docker
- create symbolic link from `/var/lib/docker` to `/usr/local/docker`
- restart docker service
- sudo systemctl edit nvidia-docker. add following:
```
[Service]
ExecStart=
ExecStart=/usr/bin/nvidia-docker-plugin -s $SOCK_DIR -d /usr/local/nvidia-driver
```
- sudo hostname Seung-titan03
- sudo systemctl restart docker nvidia-docker

[the special treatment for Ubuntu 16.04](https://forums.docker.com/t/how-do-i-change-the-docker-image-installation-directory/1169/17)

[nvidia docker issue](https://github.com/NVIDIA/nvidia-docker/issues/133)

    sudo systemctl stop docker
    sudo mv /var/lib/docker /usr/local/
    sudo ln -s /usr/local/docker /var/lib/docker
    sudo systemctl start docker
    systemctl status docker

### pull nvidia-docker image from AWS Container Registry
    sudo apt-get install python-pip
    sudo pip install awscli
    aws configure
    aws ecr get-login
    # run the output command with sudo to login docker to AWS
    sudo docker pull 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.2.9
    
### hack into the docker image
    sudo nvidia-docker run --net=host -i -t 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.2.9 bash

### pipeline
    cd /opt/ChunkFlow.jl/src/
    julia main.jl task.exp.json

## Install From Scratch
### install julia
    sudo add-apt-repository ppa:staticfloat/juliareleases
    sudo add-apt-repository ppa:staticfloat/julia-deps
    sudo apt-get update
    sudo apt-get install julia

### install julia packages in julia REPL
    Pkg.add("EMIRT")
    Pkg.checkout("EMIRT")
    Pkg.add("Watershed")
    Pkg.checkout("Watershed")
    Pkg.add("JSON")
    Pkg.add("HDF5")
    Pkg.add("DataStructures")

### install ZNNi
    git clone https://github.com/seung-lab/ZNNi.git -b multiscale --depth 1

### install spipe
    git clone https://github.com/seung-lab/spipe.git -b chunkflow --depth 1

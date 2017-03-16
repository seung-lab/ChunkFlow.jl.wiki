## Installation Using Docker
### Install nvidia-docker
- [Docker Installation](https://docs.docker.com/engine/installation/linux/ubuntulinux/)
- [Nvidia Docker Installation](https://github.com/NVIDIA/nvidia-docker/wiki/Installation)
- [Nvidia Docker Releases](https://github.com/NVIDIA/nvidia-docker/releases)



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

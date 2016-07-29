### install nvidia-docker
[docker installation](https://docs.docker.com/engine/installation/linux/ubuntulinux/)
[nvidia docker ](https://github.com/NVIDIA/nvidia-docker/wiki/Installation)

### pull nvidia-docker image from AWS Container Registry
    sudo apt-get install python-pip
    sudo pip install awscli
    aws configure
    aws ecr get-login
    

### install julia
    sudo add-apt-repository ppa:staticfloat/juliareleases
    sudo add-apt-repository ppa:staticfloat/julia-deps
    sudo apt-get update
    sudo apt-get install julia

### install ZNNi
    git clone https://github.com/seung-lab/ZNNi.git -b multiscale --depth 1

### install spipe
    git clone https://github.com/seung-lab/spipe.git -b chunkflow --depth 1

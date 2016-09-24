## make docker login to AWS
our docker image repo is in [AWS EC2 Container Service](https://console.aws.amazon.com/ecs/home?region=us-east-1#/repositories/chunkflow#images), so if your docker image was not downloaded, you need authorization from AWS.

### Install AWSCLI
    pip install awscli
    aws configure
put your ID and key, set region to be `us-east-1`

### get login authorization
    aws ecr get-login
you'll get the command to make `docker` login to AWS, run it with `sudo`

## Pipeline in local workstation or GPU server

hack into the docker image:

    sudo nvidia-docker run --net=host -i -t -v /mnt/data01:/mnt/data01 -v /mnt/data02:/mnt/data02 -v /usr/people/jingpeng/seungmount:/root/seungmount 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.4.5 bash

run pipeline

    cd /opt/ChunkFlow.jl/scripts/; julia main.jl -a pinky-stage-1 -d 0

or [directly run multiple commands](http://timmurphy.org/2015/02/27/running-multiple-programs-in-a-docker-container-from-the-command-line/)

    sudo nvidia-docker run --net=host -i -t -v /mnt/data01:/mnt/data01 -v /mnt/data02:/mnt/data02 -v /usr/people/jingpeng/seungmount:/root/seungmount 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.4.5 bash -c 'cd /opt/ChunkFlow.jl/scripts/  && julia main.jl -a pinky-stage-1 -d 0'

this doesn't work now, can not find caffe. seems this did not execute `.bashrc` file. add these should work.

```
export PYTHONPATH=$PYTHONPATH:/OPT
export PYTHONPATH=$PYTHONPATH:/opt/caffe/python
export PYTHONPATH=$PYTHONPATH:/opt/kaffe/layers
export PYTHONPATH=$PYTHONPATH:/opt/kaffe
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/opt/caffe/build/lib
```

## Pipeline in AWS instances
### mount the local instance storage

    lsblk
    sudo mkfs.ext4 /dev/xvdb
    sudo mkfs.ext4 /dev/xvdc
    sudo mount /dev/xvdb /tmp
    sudo mount /dev/xvdc /mnt

### run docker in cpu instance
should mount the `/usr/lib/` for omni
    
    docker run --net=host -i -t -v /tmp:/tmp -v /mnt:/mnt -v /usr/lib:/usr/lib 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.3.1 bash

### run docker in gpu instance

mount the instance storage to `/tmp`, which was mounted in `/mnt` in default.

    docker run --net=host -i -t -v /tmp:/tmp -v /mnt:/mnt 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.3.1 bash
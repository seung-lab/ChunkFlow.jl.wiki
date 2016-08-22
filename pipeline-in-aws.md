### mount the local instance storage

    lsblk
    sudo mkfs.ext4 /dev/xvdb
    sudo mkfs.ext4 /dev/xvdc
    sudo mount /dev/xvdb /tmp
    sudo mount /dev/xvdc /mnt

### run docker in cpu instance
should mount the `/usr/lib/` for omni
    
    docker run --net=host -i -t -v /tmp:/tmp -v /mnt:/mnt -v /usr/lib:/usr/lib 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.2.9 bash

### run docker in gpu instance

mount the instance storage to `/tmp`, which was mounted in `/mnt` in default.

    docker run --net=host -i -t -v /tmp:/tmp -v /mnt:/mnt 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.2.9 bash
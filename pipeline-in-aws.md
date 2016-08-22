## mount the local instance storage

    lsblk
    sudo mkfs.ext4 /dev/xvdb
    sudo mkfs.ext4 /dev/xvdc
    sudo mount /dev/xvdb /tmp
    sudo mount /dev/xvdc /mnt

## run docker in gpu instance

mount the instance storage to `/tmp`, which was mounted in `/mnt` in default.

    nvidia-docker run --net=host -i -t -v /mnt:/tmp 098703261575.dkr.ecr.us-east-1.amazonaws.com/chunkflow:v0.2.9 bash
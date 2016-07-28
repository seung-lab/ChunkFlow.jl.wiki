# run docker

mount the instance storage to `/tmp`, which was mounted in `/mnt` in default.
    docker run --net=host -v /mnt:/tmp -i -t nvidia/cuda bash
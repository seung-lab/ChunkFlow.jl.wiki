### Special setting for TitanX servers
The TitanX servers uses Ubuntu 16.04 OS. The docker image lives in `/var/lib/docker`, but the `/var` partition is too small to fit in our docker images. The `/usr` is relatively large. So we need to change the image storage to `/usr`. 

- stop docker service
- copy docker directory to /usr/local/docker
- create symbolic link from `/var/lib/docker` to `/usr/local/docker`
- restart docker service

commands:

    sudo hostname Seung-titan03
    sudo systemctl restart docker nvidia-docker
    sudo systemctl stop docker
    sudo mv /var/lib/docker /usr/local/
    sudo ln -s /usr/local/docker /var/lib/docker
    sudo systemctl edit nvidia-docker. 

add following:
```
[Service]
ExecStart=
ExecStart=/usr/bin/nvidia-docker-plugin -s $SOCK_DIR -d /usr/local/nvidia-docker-test
```

continue commands:

    sudo mkdir /usr/local/nvidia-docker-test
    sudo chown nvidia-docker /usr/local/nvidia-docker-test

restart and check:

    sudo systemctl restart docker nvidia-docker
    systemctl status docker

### References

- [the special treatment for Ubuntu 16.04](https://forums.docker.com/t/how-do-i-change-the-docker-image-installation-directory/1169/17)
- [nvidia docker issue](https://github.com/NVIDIA/nvidia-docker/issues/133)
- [create volume permission error](https://github.com/NVIDIA/nvidia-docker/issues/148)

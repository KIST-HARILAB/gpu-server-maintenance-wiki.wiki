## Create a Dockerfile
### Example
```python
FROM nvidia/cuda:12.2.0-devel-ubuntu20.04

ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y openssh-server sudo vim
RUN apt-get update && apt-get install ffmpeg libsm6 libxext6  -y

EXPOSE 22

RUN service ssh start
```

## Create a docker container
```bash
docker build -t $IMAGE ./
```
```bash
sudo docker run -d -it --gpus all --ipc=host -v $SERVERHOMEDIR:/root -p $IPADDR:22 --name $NAME $IMAGE
```

```bash
docker exec -it $NAME /bin/bash
```
```bash
# inside the container

# setting password 1234
passwd root 

# uncomment and yes to root login
vi /etc/ssh/sshd_config

service ssh restart
```

```bash
docker ps -a
```
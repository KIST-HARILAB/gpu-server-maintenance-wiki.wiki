## Create a Dockerfile

```bash
mkdir ~/dockerfiles
vi ~/dockerfiles/Dockerfile
```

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
# inside ~/dockerfiles

docker build -t $IMAGE ./
```
```bash
sudo docker run -d -it --gpus all --ipc=host -v $MOUNTPOINT:/root -p $PORT:22 --name $NAME $IMAGE

# example) sudo docker run -d -it --gpus all --ipc=host -v /media/data-24t/root-dirs/my:/root -v /media/data-24t/data-dirs/my:/root/data-24t -p 50000:22 --name my cuda12.1.0_ubuntu20.04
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

## Set the automatic restart policy
```bash
docker update --restart always $(docker ps -q)
```

## Let the user know
### Example
```
아래와 같이 GPU 서버 접속을 위한 도커 컨테이너 생성이 완료되어 알려드립니다.
초기 비밀번호는 1234 이며 passwd root 로 비밀번호 변경 후 사용하시기 바랍니다.

ssh root@$SERVERIP -p $PORT
passwd root
```
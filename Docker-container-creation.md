## Create a Dockerfile

```bash
mkdir ~/dockerfiles
vi ~/dockerfiles/Dockerfile
```

### Example
```python
FROM nvidia/cuda:12.2.2-devel-ubuntu22.04

ARG DEBIAN_FRONTEND=noninteractive

RUN sed -i 's/archive.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list && \
    sed -i 's/security.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list

RUN apt-get update && apt-get install -y openssh-server sudo vim ffmpeg libsm6 libxext6 \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir /var/run/sshd

RUN echo "1234" | sudo -S sh -c 'echo "root:1234" | chpasswd'
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

RUN sed 's@session\s*required\s*pam_loginuid.so@session optional pam_loginuid.so@g' -i /etc/pam.d/sshd

ENV NOTVISIBLE="in users profile"
RUN echo "export VISIBLE=now" >> /etc/profile

EXPOSE 22

RUN service ssh start

CMD ["/usr/sbin/sshd", "-D"]
```

## Create a docker container
```bash
# inside ~/dockerfiles

docker build -t $IMAGE ./
```
```bash
sudo docker run --restart=always -d -it --gpus all --ipc=host -v $MOUNTPOINT:/root -p $PORT:22 --name $NAME $IMAGE

# example) sudo docker run --restart=always -d -it --gpus all --ipc=host -v /media/data-24t/root-dirs/my:/root -v /media/data-24t/data-dirs/my:/root/data-24t -p 50000:22 --name my cuda12.1.0_ubuntu20.04
```

```bash
docker ps -a
```

## Let the user know
### Example
```
아래와 같이 GPU 서버 접속을 위한 도커 컨테이너 생성이 완료되어 알려드립니다.
초기 비밀번호는 1234 이며 passwd root 로 비밀번호 변경 후 사용하시기 바랍니다.

ssh root@$SERVERIP -p $PORT
passwd root
```
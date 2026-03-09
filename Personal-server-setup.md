## Access the personal server container

```bash
ssh root@$SERVERIP -p $PORT
```

## Change the password and add a user
```
# default passwd: 1234
# change the password
passwd root

# add a user
useradd -m $USER -g sudo -s /bin/bash
passwd $USER

# uncomment the root login
vi /etc/ssh/sshd_config

# before ubuntu 22.10
sudo service ssh restart

# after ubuntu 22.10
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

## Install conda
```
mkdir Downloads
cd Downloads
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

## Create a workspace directory
```
mkdir workspaces
```

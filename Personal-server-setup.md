```bash
ssh root@$SERVERIP -p $PORT
```

```
# default passwd: 1234
# change the password
passwd root

# add a user
useradd -m $USER -g sudo -s /bin/bash
passwd $USER

# uncomment the root login
vi /etc/ssh/sshd_config
sudo service ssh restart
```

```
mkdir Downloads
cd Downloads
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

```
mkdir workspaces
```

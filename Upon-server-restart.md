## Start all the docker containers
```bash
docker start $(docker ps -a -q)
```
## Start ssh service 
```bash
for i in `docker ps -q`; do docker exec -it $i bash -c 'service ssh start'; done
```

## Setup for the GPUs
```bash
sudo nvidia-smi -pm 1
```
```bash
sudo nvidia-smi -pl 250
```

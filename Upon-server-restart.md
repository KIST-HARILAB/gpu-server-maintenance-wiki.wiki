## [_NO NEED_] Start all the docker containers 
```bash
docker start $(docker ps -a -q)
```
## Start ssh service 
```bash
for i in `docker ps -q`; do docker exec -it $i bash -c 'service ssh start'; done

# if error occurs, do the following individually 
docker exec -it $CONTAINERNAME /bin/bash -c "service ssh restart"
```

Set up the crontab
```bash
sudo crontab -e
```

Write the below
```bash
@reboot nvidia-smi -pm 1
@reboot nvidia-smi -pl 250
@reboot docker start $(docker ps -a -q)
@reboot for i in `docker ps -q`; do docker exec -it $i bash -c 'service ssh start'; done
```                                                                                   
```bash
sudo service docker stop
```

```bash
sudo su
```

```bash
vi /var/lib/docker/{CONTAINER ID}/config.v2.json
```

Add a mounting point like below
```bash
"MountPoints":{"/data":{"Source":"/data-24T/data-dirs/ggkim3","Destination":"/data","RW":true,"Name":"","Driver":"","Type":"bind","Propagation":"rprivate","Spec":{"Type":"bind","Source":"/data-24T/data-dirs/ggkim3","Target":"/data"},"SkipMountpointCreation":false}}
```

```bash
sudo service docker start
```
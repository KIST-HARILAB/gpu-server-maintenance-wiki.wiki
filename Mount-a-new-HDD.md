Check a new HDD mounted
```bash
sudo fdisk -l
```
or
```bash
lsblk
```

Format
```bash
sudo mkfs.ext4 /dev/sdb
```

Create a mounting point
```bash
sudo mkdir /data
```

Mount the HDD
```bash
sudo vi /etc/fstab
```
Add the line
```bash
/dev/sdb    /data    ext4    defaults    0    0
```
Check
```bash
sudo mount -a
```


Check current GPU power status
```
nvidia-smi -q -d POWER
```

Set the power limit as 200 (can be any number)
```
sudo nvidia-smi -pl 200
```
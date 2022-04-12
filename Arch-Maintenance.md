Install updated:

```bash
paru
```

Clean the system:

```bash
paru -c
paru -Scc
rm -rf ~/.cache/*
sudo journalctl --vacuum-size=50M
```

# Useful commands:

List all the disks:

```bash
lsblk
```
Free space:

```bash
df -h
```

Free memory:

```bash
free -h
```

Logs:

```bash
journalctl -u bluetooth
journalctl --since=today
sudo dmesg | grep 'Bluetooth'
```

Copy all files:

```bash
find folder0 -type f -exec cp {} targetfolder \;
```
Screenshots:

* print (full screen)
* shift + print (select area)
* alt + print (window)

Press ctrl to save in clipboard instead saving the file

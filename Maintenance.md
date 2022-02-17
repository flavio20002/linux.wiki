Install updated:

```bash
paru
```

Clean the system:

```bash
paru -c
rm -rf ~/.cache/*
sudo journalctl --vacuum-size=50M
```
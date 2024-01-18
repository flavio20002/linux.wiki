# Virtualbox

```
mhwd-kernel -li
Currently running: 5.4.0-1-MANJARO (linux54)
sudo pacman -Syu virtualbox linux54-virtualbox-host-modules
sudo vboxreload
pamac search virtualbox-ext-oracle
pamac build virtualbox-ext-<your-decision>
```


```
sudo usermod -a -G vboxusers $USER
reboot
```

Disattiva acquisizione automatica della tastiera.

# Printer

Enable printer discovery:

`
sudo systemctl enable --now avahi-daemon.service
`

Check printer discovery service:

`
systemctl status avahi-daemon
`

# Arduino

```
sudo usermod -a -G uucp flavio
```


# Dell Battery

```
sudo /opt/dell/dcc/cctk --primarybatterycfg=Standard
sudo /opt/dell/dcc/cctk --primarybatterycfg=Custom:80-85
```

# Rclone

```
rclone config
systemctl --user enable rclone@GoogleDrive
systemctl --user start rclone@GoogleDrive
```

# Software list

- OBS Studio
- QtPass
- Visual Studio Code
- Authenticator
- Oracle VM Virtualbox
- Gittyup
- Mybsmart
- Booktab
- Kgpg
- Da vinci Resolve
- Flutter
- Gimp
- Inkscape
- Google Chrome
- Audacity
- VLC
- Zathura
- Adobe reader
- Only Office
- Arduino IDE


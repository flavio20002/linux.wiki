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

`
sudo usermod -a -G uucp flavio

# Dropbox

`
sudo usermod -a -G vboxusers $USER
reboot
`
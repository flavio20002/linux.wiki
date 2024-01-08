# Printer

Enable printer discovery:

`
sudo systemctl enable --now avahi-daemon.service
`

Check printer discovery service:

`
systemctl status avahi-daemon
`
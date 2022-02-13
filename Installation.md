This guide helps to install Arch

Installation:

```bash
loadkeys it
timedatectl set-ntp true
iwctl
```

In iwctl console:

```bash
device list
station device scan
station device get-networks
station device connect SSID
```

Launch:

```bash
archinstall
```

* linux-zen kernel
* add networkmanager and firefox as a package to install

Launch Network manager and Wifi

```bash
sudo systemctl enable NetworkManager
sudo systemctl start NetworkManager
```

Install Paru:

```bash
sudo pacman -S git
sudo pacman -S --needed base-devel
git clone https://aur.archlinux.org/paru.git
cd paru
makepkg -si
```
Change resolution on GDM if needed

```bash
sudo cp ~/.config/monitors.xml /var/lib/gdm/.config/
sudo chown gdm:gdm /var/lib/gdm/.config/monitors.xml
```
This guide helps to install Arch:

# Arch Installation from Usb installer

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
* select it as keyboard language
* select Italy
* select the disk where to install
* custom partiton
  * /boot 5MB, 513MB fat32
  * / 518MB, 100% ext4
* select ext4
* select no encryption
* select no Grup
* select swap
* type hostname
* linux kernel
* choose Open Source Drivers
* select Network Manager
* choose Europe/Rome

# Install Paru:

```bash
sudo pacman -S git
sudo pacman -S --needed base-devel
git clone https://aur.archlinux.org/paru-bin.git
cd paru
makepkg -si
```

# Generate Locale (Only Gnome)

```bash
locale
sudo nano /etc/locale.gen # Decomment the row
sudo locale-gen
sudo localectl set-locale LANG=it_IT.UTF-8
```

# Clean system (Only Gnome)

```bash
paru -R \
    epiphany \
    cheese \
    totem \
    gnome-software-packagekit-plugin \
    gnome-software
```

# Install packages

Decomment multilib repository and install:

```bash
sudo nano /etc/pacman.conf
paru 
```

Base:

```bash
paru -S \
    timeshift \
    gparted \
    onlyoffice-bin \
    keeweb-desktop-bin \
    foxitreader \
    evolution \
    mesa-utils \
    google-chrome \
    guvcview \
    yt-dlp \
    clipgrab \
    dialog \
    dropbox \
    baobab \
    grsync \
    pamac-aur \
    archlinux-appstream-data-pamac\
    pdfarranger \
    ktuberling \
    steam
```

Multimedia:

```bash
paru -S \
    ocenaudio-bin \
    shotcut \
    rawtherapee \
    celluloid \
    gimp \
    handbrake
```

Develop:

```bash
paru -S \
    visual-studio-code-bin \
    android-studio \
    gitkraken
```

# Configure Nvidia card:

Get information about graphical cards:

```bash
lspci -k | grep -A 2 -E "(VGA|3D)"
```

See which card is active:

```bash
glxinfo | grep "OpenGL renderer"
```

## Proprietary drivers (Only Gnome)

```bash
paru -S linux-headers nvidia-470xx-dkms envycontrol
```
Switch to nvidia:

```bash
sudo envycontrol --switch nvidia
```

Switch to intel:

```bash
sudo envycontrol --switch integrated
```

## Proprietary drivers (Only Kde)

```bash
paru -S linux-headers nvidia-470xx-dkms optimus-manager
```
Switch to nvidia:

```bash
optimus-manager --switch nvidia
```

To use nvidia card, you must select X11 in SDDM screen

Switch to intel:

```bash
optimus-manager --switch integrated
```
# Printer:

Install:

```bash
paru -S cups system-config-printer epson-inkjet-printer-escpr
```

Enable service:

```bash
sudo systemctl enable cups.socket --now
```

# Bluetoooth:

Enable bluetooth service:

```bash
sudo systemctl enable bluetooth.service --now
```

Disable suspend on idle:

```bash
sudo sed -i '/^load-module module-suspend-on-idle$/s/^/#/' /etc/pulse/default.pa
cat /etc/pulse/default.pa | grep suspend-on-idle
```

Restart bluetooth:

```bash
sudo rmmod btusb
sudo modprobe btusb
```

# Tools

## Configure Fstrim for SSD

```bash
sudo systemctl enable fstrim.timer --now
```

## Dropbox

Prevent autoupdate:

```bash
rm -rf ~/.dropbox-dist
install -dm0 ~/.dropbox-dist
```

## Node Js

Run:

```bash
paru -S nvm
echo "source /usr/share/nvm/init-nvm.sh" >> ~/.bashrc
```

Restart shell and run:

```bash
nvm install --lts
```

## Python

```bash
paru -S python-pip
```

Use pipenv:

```bash
sudo pip install pipenv
pipenv install package1 package2 ...
pipenv install
```

## Ventoy

```bash
paru -S ventoy-bin
/opt/ventoy/VentoyGUI.x86_64
```

## Docker

```bash
paru -S docker docker-compose
sudo usermod -aG docker $(whoami)
sudo systemctl enable docker.service --now
```

## Flutter

```bash
paru -S flutter cmake ninja clang
sudo chown -R $USER /opt/flutter
flutter config --enable-linux-desktop
```

## SSH
Create id_rsa in ~/.ssh

```bash
chmod 600 ~/.ssh/id_rsa
```

### Timeshift

![image](https://user-images.githubusercontent.com/10809301/160802161-5707f0cc-2274-4a97-9b8e-29f8607a6dc9.png)

# Workarounds

## Torchlight

Right click and add in launch options:

```bash
LD_PRELOAD=/usr/lib/libfreetype.so.6 %command%
```

## System D Bootloader resolution

```bash
sudo nano /boot/loader/loader.conf
```

Add:

```bash
console-mode max
```

### Disable suspend on lid closed

```bash
sudo nano /etc/systemd/logind.conf
```
Add:

```bash
HandleLidSwitch=ignore
```


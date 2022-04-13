This guide helps to install Fedora:

# Install Snap:

```bash
sudo dnf install snapd
sudo ln -s /var/lib/snapd/snap /snap
```

# Install Snap Apps:

```bash
snap install snap-store
snap install flutter --classic
snap install android-studio --classic
```

# Install FlatPak apps:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub org.audacityteam.Audacity
flatpak install flathub org.gimp.GIMP
flatpak install flathub org.onlyoffice.desktopeditors
flatpak install flathub com.dropbox.Client
flatpak install flathub com.github.unrud.VideoDownloader
flatpak install flathub org.kde.ktuberling
flatpak install flathub com.github.jeromerobert.pdfarranger
flatpak install flathub org.kde.okular
flatpak install flathub org.shotcut.Shotcut
flatpak install flathub com.rawtherapee.RawTherapee
flatpak install flathub org.videolan.VLC
flatpak install flathub io.github.celluloid_player.Celluloid
flatpak install flathub fr.handbrake.ghb
flatpak install flathub com.visualstudio.code
```

# Install packages

```bash
sudo dnf install \ 
    google-chrome \
    timeshift \
    gnome-extensions-app \
    grsync \
    dialog \
    gparted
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

## Dropbox

Prevent autoupdate:

```bash
rm -rf ~/.dropbox-dist
install -dm0 ~/.dropbox-dist
```

## Node Js

Run:

```bash
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash   
```

Restart shell and run:

```bash
nvm install --lts
```

## Python

```bash
sudo dnf install python3-pip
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
sudo dnf install docker docker-compose
sudo usermod -aG docker $(whoami)
sudo systemctl enable docker.service --now
docker run --rm hello-world #Test
```

## Flutter

```bash
paru -S cmake ninja clang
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


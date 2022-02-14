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
* select it as keyboard language
* select Italy
* select the disk where to install
* select wipe all
* select btrfs
* select no encryption
* select no Grup
* select swap
* type hostname
* linux kernel
* add networkmanager as a package to install
* select Network Manager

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

# Configure Nvidia card:

Get information about graphical cards:

```bash
lspci -k | grep -A 2 -E "(VGA|3D)"
```
Install Nvidia drivers

```bash
paru -S nvidia-470xx-dkms xorg-xrandr mesa-utils
```
Edit config file:

```bash
sudo nano /etc/X11/xorg.conf.d/10-nvidia-drm-outputclass.conf
```

Add the following content:

```
Section "OutputClass"
    Identifier "intel"
    MatchDriver "i915"
    Driver "modesetting"
EndSection

Section "OutputClass"
    Identifier "nvidia"
    MatchDriver "nvidia-drm"
    Driver "nvidia"
    Option "AllowEmptyInitialConfiguration"
    Option "PrimaryGPU" "yes"
    ModulePath "/usr/lib/nvidia/xorg"
    ModulePath "/usr/lib/xorg/modules"
EndSection
```

Edit the files:

```bash
sudo nano /usr/share/gdm/greeter/autostart/optimus.desktop
sudo nano /etc/xdg/autostart/optimus.desktop
```

Add the following content:

```
[Desktop Entry]
Type=Application
Name=Optimus
Exec=sh -c "xrandr --setprovideroutputsource modesetting NVIDIA-0; xrandr --auto"
NoDisplay=true
X-GNOME-Autostart-Phase=DisplayServer
```

Reboot and check if enabled:

```bash
glxinfo | grep NVIDIA
```

Change resolution on GDM if needed

```bash
sudo cp ~/.config/monitors.xml /var/lib/gdm/.config/
sudo chown gdm:gdm /var/lib/gdm/.config/monitors.xml
```
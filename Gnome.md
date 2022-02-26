# Settings

* Change touchpad scrolling behavior
* Enable touchpad tap to click
* Disable suspend on lid close from gnome-tweaks (General) and auto suspend
* Disable activity overview hot corner from gnome-tweaks (Top Bar)
* Disable updates in Gnome Software

Disable suspending:


```bash
sudo -u gdm dbus-launch gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
sudo -u gdm dbus-launch gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type 'nothing'
```

# Resolution

Apply Gnome resolution also to GDM.

```bash
sudo cp ~/.config/monitors.xml /var/lib/gdm/.config/
sudo chown gdm:gdm /var/lib/gdm/.config/monitors.xml
```

# MacOs Theme

* Launch the following commands:
```bash
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git
cd WhiteSur-gtk-theme
# Install theme
./install.sh -c dark -c light
# Install theme accent
./install.sh -t all
# Others
./install.sh -s 220
./install.sh -N mojave
./tweaks.sh -f -e
paru -S gnome-shell-extension-dash-to-dock-gnome41-git
./tweaks.sh -d
```

* Download wallpapers from https://github.com/vinceliuice/WhiteSur-wallpapers and copy them into ~/WhiteSur-gtk-theme

* Set the wallpaper
* Launch the following commands:

```bash
sudo ./tweaks.sh -g -b my picture.png
paru -S whitesur-icon-theme-git
paru -S extra/gnome-tweaks
gnome-tweaks
```

* Under Appearance, change Application theme and Icons theme.
* Under Window Titlebars, move placement to left and enable all the three buttons
* Perform a logout and a login

* Launch the following commands:

```bash
paru -S gnome-shell-extension-just-perfection-desktop-git
```
* Perform a logout and a login
* Open **Extensions** App
* Enable Just Perfection
  * Disable Search
  * Change Startup Status do Desktop
* Enable Dash to Dock
  * Edit auto hide, remove push to show and apply in full screen mode





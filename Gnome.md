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

Order Apps by name:

```bash
gsettings set org.gnome.shell app-picker-layout "[]"
```

# Resolution

Apply Gnome resolution also to GDM.

```bash
sudo cp ~/.config/monitors.xml /var/lib/gdm/.config/
sudo chown gdm:gdm /var/lib/gdm/.config/monitors.xml
```

# Extensions

* Launch the following commands:

```bash
paru -S gnome-shell-extension-just-perfection-desktop-git \
        gnome-shell-extension-appindicator
```

```bash
gnome-tweaks
```

* Under Window Titlebars, move placement to right and enable all the three buttons
* Perform a logout and a login
* Open **Extensions** App
* Enable Just Perfection
  * Disable Search
  * Change Startup Status to Desktop
* Enable App Indicator

# Windows Theme

```bash
paru -S gnome-shell-extension-desktop-icons-ng \
        gnome-shell-extension-dash-to-panel \
        gnome-shell-extension-arc-menu
```

# MacOs Theme

* Launch the following commands:

```bash
paru -S gnome-shell-extension-dash-to-dock \
        whitesur-icon-theme-git
```

```bash
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git
cd WhiteSur-gtk-theme
./install.sh -c light # Install theme
./install.sh -s 220 # Nautilus
./install.sh -N mojave # Nautilus
./tweaks.sh -d # Dash to Dock
```

* Download wallpapers from https://github.com/vinceliuice/WhiteSur-wallpapers and copy them into ~/WhiteSur-gtk-theme

* Set the wallpaper
* Launch the following commands:

```bash
sudo ./tweaks.sh -g -b my picture.png
gnome-tweaks
```

* Under Appearance, change Application theme and Icons theme.
* Under Window Titlebars, move placement to right and enable all the three buttons
* Perform a logout and a login
* Open **Extensions** App
* Enable Dash to Dock
  * Edit auto hide
  * Remove push to show and apply in full screen mode.
  * Move application button beginning
  * Icon Size 64
* Enable User Themes (White-Sur)


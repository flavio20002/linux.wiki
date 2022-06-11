# Settings

* Change touchpad scrolling behavior
* Enable touchpad tap to click
* Disable activity overview hot corner from gnome-tweaks (Top Bar)
* Disable updates in Gnome Software

Evince zoom:

```bash
gsettings set org.gnome.Evince page-cache-size 2014
```


# Extensions

* https://extensions.gnome.org/extension/3843/just-perfection/
* https://extensions.gnome.org/extension/615/appindicator-support/
* https://extensions.gnome.org/extension/2087/desktop-icons-ng-ding/
* https://extensions.gnome.org/extension/1160/dash-to-panel/
* https://extensions.gnome.org/extension/3628/arcmenu/
* https://extensions.gnome.org/extension/4222/hot-edge/

```bash
gnome-tweaks
dconf reset -f /org/gnome/shell/extensions/dash-to-panel/
```

* Under Window Titlebars, move placement to right and enable all the three buttons
* Open **Extensions** App
* Just Perfection
  * Change Startup Status to Desktop
  * Window Demands Attention Focus


## Change GDM Wallpaper

```bash
sudo dnf copr enable zirix/gdm-wallpaper 
sudo dnf install gdm-wallpaper
sudo set-gdm-wallpaper /path/to/image.png
```

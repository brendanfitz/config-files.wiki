# Fedora Suspend Not Turning Off Fans

[Source](https://discussion.fedoraproject.org/t/laptop-appears-to-sleep-but-not-suspend/77193)

command:

```sudo grubby --args="mem_sleep_default=deep" --update-kernel=ALL```

to reset:

```sudo grubby --remove-args="mem_sleep_default=deep" --update-kernel=ALL```

# Using Xorg instead of Wayland for Fedora

I haven't figured out how to make Wayland work with Nvidia and it's not worth the effort at this point. x11 works fine and I honestly don't notice a difference. To make the change permanant:

Open `/etc/gdm/custom.conf` and uncomment the line

```
WaylandEnable=false
```

Add the following line to the [daemon] section:

```
DefaultSession=gnome-xorg.desktop
```

Then reboot and you're all set!

See [this link](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/)

# Creating a Desktop File

I :heart: Rofi. A great trick for adding custom application is to create a `*.desktop` file.

All desktop files are kept in `~/.local/share/applications/` or `usr/share/applications`.

You can any `*.desktop` there to create a new file that will appear in Rofi's `drun` launcher mode.

Here is an example of one I used to create jupyter notebook program.

```ini
[Desktop Entry]
Name=Jupyter Notebook
Type=Application
Icon=/home/brendan/.jupyter/jupyter-icon.svg
Exec=/home/brendan/anaconda3/bin/jupyter notebook %U
Terminal=False
```

# Allow Wake from USB

Trying [this link](https://www.makeuseof.com/wake-your-linux-pc-from-suspend-using-usb-devices/) out rn

# Running OpenRGB profile on startup - THIS FAILED!

[Resource Link](https://stackoverflow.com/questions/8247706/start-script-when-gnome-starts-up)

Start OpenRGB in sudo mode. This ensures it has access to all the lighty stuff. I haven't figured out how to do that locally.

```bash
sudo openrgb
```
Open the following file:

```bash
sudo vim /etc/xdg/autostart/open_rgb_blue_fans.desktop
```

Add the following desktop configuration to the file:

```ini
[Desktop Entry]
Name=OpenRGBBlueFans
GenericName=OpenRGB Light Blue Fans
Comment=Turns case fans and strip blue
Exec=openrgb -p /root/.config/OpenRGB/light_blue_big_fans.orp
Terminal=false
Type=Application
X-GNOME-Autostart-enabled=true
```
# Filtering Files in Nautilus

Hit `Ctrl + S` and pop up box comes up.

To filter out annoying GoPro files enter `*.LRV, *.THM` and they'll all be selected.

[Reference](https://askubuntu.com/questions/503941/nautilus-how-filter-every-files-by-extension)

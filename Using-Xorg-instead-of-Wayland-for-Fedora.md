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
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

# Allow Wake from USB

Trying [this link](https://www.makeuseof.com/wake-your-linux-pc-from-suspend-using-usb-devices/) out rn

# Nvidia

## Resources

* [Arch Wiki](https://wiki.archlinux.org/title/NVIDIA)
* [Arch NVIDIA/Tips and tricks](https://wiki.archlinux.org/title/NVIDIA/Tips_and_tricks)

## Installation

```pacman -S nvidia nvidia-utils nvtop ```

Remove `kms` from the `HOOKS` array in `/etc/mkinitcpio.conf`.

Regenerate the initramfs by running:

```mkinitcpio -P```

## DRM kernel mode setting

Open the file `/etc/mkinitcpio.conf`.

Find the line:

MODULES=()

and update it to include

MODULES=()

```  138  systemctl enable nvidia-suspend.service
  139  systemctl enable nvidia-hibernate.service

After reboot, check the driver is running in modesettings mode by running

```cat /sys/module/nvidia_drm/parameters/modeset```

If this returns `Y`, you're all set.

## Preserve video memory after suspend

Create the file `/etc/modprobe.d/nvidia-power-management.conf` and add the following line:

```options nvidia NVreg_PreserveVideoMemoryAllocations=1 NVreg_TemporaryFilePath=/var/tmp```

Enable nvidia sleep and hibernate by running the following lines:

```
systemctl enable nvidia-suspend.service
systemctl enable nvidia-hibernate.service
```

Do not enable `nvidia-resume.service`
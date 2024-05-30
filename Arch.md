# Arch Setup
## Installation
### References
* [Arch Installation Guide](https://wiki.archlinux.org/title/installation_guide)
* [It's Foss](https://itsfoss.com/install-arch-linux/)
* [phonenixNap](https://phoenixnap.com/kb/arch-linux-install)
* [freeCodeCamp](https://www.freecodecamp.org/news/how-to-install-arch-linux/)
* [Javi Palacios' Guide](https://gist.github.com/fjpalacios/441f2f6d27f25ee238b9bfcb068865db) (includes i3 setup)
## Instructions
set the keyboard
```
ls /usr/share/kbd/keymaps/**/*.map.gz
loadkeys us
```
verify the bootmode (make sure the bootmode is efi by seeing if the below returns a list of files)

```
ls /sys/firmware/efi/efivars
```
### partition the disks
first check for what devices are available
```
fdisk -l
```
now select the disk you want to format
```
fdisk /dev/[sda][nvme0n1]
```
see `It's Foss` guide for formatting (you can answer yes to remove signature if you're formatting a new drive and are okay with overwriting the drive)
finally we need to format each drive
format the efi drive
```
mkfs.fat -F32 /dev/[sda1][nvme0n1p1]
mkfs.ext4 /dev/[sda2][nvme0n1p2]
```
### wifi
start the interactive utility called itwctl
```
iwctl
```
list available devices
```
device list
```
scan for networks
```
station wlan0 scan
station wlan0 get-networks
```
exit network prompt with **CTRL-D**
check connection
```
ping -c 3 www.google.com
```
### install xorg
`sudo pacman -S xorg-server xorg-apps xorg-xinit xdg-utils xautolock`

### install i3 (with gaps)
`sudo pacman -S i3-gaps alacritty`

### amd utils and nvidia
`sudo pacman -S xf86-video-amdgpu mesa nvidia`

## Post Install

### Connect to wifi after Initial Setup
```
nmcli device wifi connect [Wifi Network Name] password [password]
```

### gui packages
```
sudo pacman -S i3-gaps alacritty picom polybar rofi feh
```
### install fonts
```
sudo pacman -S ttf-dejavu noto-fonts ttf-ubuntu-font-family ttf-freefont ttf-liberation ttf-roboto terminus-font powerline-fonts
```

## Programs

### Power Management
install `xautolock` and add the following line to the bottom of the i3 config file (the number after `-time` is the minutes before suspending to ram)
```
exec xautolock -time 30 locker "systemctl suspend" -detectsleep
```

### xorg and xinit
TODO: Configure [desktop file applications](https://github.com/brendanfitz/config-files/edit/master/arch/README.md) for things like jupyter
### yay (AUR package manager)
```
cd /opt/
sudo git clone https://aur.archlinux.org/yay-git.git
sudo chown -R brendan:brendan ./yay-git
cd yay-git/
makepkg -si
```
### browser and media player
```
sudo pacman -S firefox vlc --needed
```

### manpages
```
sudo pacman -S man
```

### openrgb
```
sudo pacman -S i2cdetect i2c-tools lm_sensors
```

### python
```
sudo pacman -S python-pip
```

### libreoffice
add the fresh for the beta versions
```
sudo pacman -S libreoffice[-fresh]
```

### i3
### Alacritty
### Vim
### picom
### polybar
### rofi
### audio/bluetooth
See [guide from Linux Hint](https://linuxhint.com/configure_bluetooth_arch_linux/)
```
sudo pacman -S pulseaudio pulseaudio-bluetooth bluez bluez-utils blueman
```
### ranger

Great [introduction to Ranger](https://linuxconfig.org/introduction-to-ranger-file-manager)

Install w3m for viewing photos in alacritty

```
sudo pacman -S ranger w3m
```

### arduino
install packages
```
sudo pacman -S arduino arduino-cli arduino-avr-core
```
add to group for using ports
```
sudo usermod -aG uucp brendan
```
create a config
```
arduino-cli config init
```
install avr
```
arduino-cli core install arduino:avr
```
list devices
```
arduino-cli board list
```
example usage
```
arduino-cli sketch new MyFirstSketch
arduino-cli compile --fqbn  arduino:avr:nano ~/Arduino/MyFirstSketch
arduino-cli upload -p /dev/ttyUSB0 --fqbn arduino:avr:nano -v MyFirstSketch
```
### samba nas
[Helpful reference link]()
```
pacman -S samba
```
downlad the [default configuration file](https://raw.githubusercontent.com/zentyal/samba/master/examples/smb.conf.default) and copy it
```
sudo cp /etc/samba/smb.conf.default /etc/samba/smb.conf
```
test configuration file syntax
```
testparm
```
add user access to the server
```
sudo pdbedit -a -u brendan
```
restart services and enable them
```
sudo systemctl restart smb nmb
sudo systemctl enable smb nmb
```
list public shares
```
smbclient -L 192.168.50.1 -U%
```
make directory for manual mount
```
sudo mkdir /mnt/ElliesHD
```
manually mount
```
sudo mount -t cifs //192.168.50.1/ElliesHD /mnt/ElliesHD -o username=[username],password=[password],uid=1000,gid=1000,vers=2.0
```
### Stop Firefox from Restoring Sessions

Firefox can be annoying and always restores sessions after a shutdown. [This link](https://support.mozilla.org/en-US/kb/restore-previous-session#w_configuring-session-restore) explains how to change that.

### How to remove a program

[Link](https://linuxhint.com/remove_package_dependencies_pacman_arch_linux/)

### How to add a program to Rofi's Rocket Menu Launcher

[Link](https://forum.archlabslinux.com/t/how-to-add-a-program-to-rofi-and-the-rocket-menu/437)


# Copy Paste in Vim with Alacritty

I keep having an issue where I can't copy/paste from Vim in Alacritty.

Per [this post](https://superuser.com/questions/436890/cant-copy-to-clipboard-from-vim), the solve seems
to be running `:set mouse=v`.

I added this to the last line of my vimrc but it still isn't working.

I'm wondering if it's the way arch is sourcing my vimrc. Right now my vimrc is located in `/etc/vimrc`. Maybe I need to add it to another vimrc?

# Nvidia

# Nvidia

## Resources

* [Arch Wiki](https://wiki.archlinux.org/title/NVIDIA)
* [Arch NVIDIA/Tips and tricks](https://wiki.archlinux.org/title/NVIDIA/Tips_and_tricks)

## Installation

```pacman -S nvidia nvidia-utils nvtop ```

Regenerate the initramfs by running:

```mkinitcpio -P```

## DRM kernel mode setting

Remove `kms` from the `HOOKS` array in `/etc/mkinitcpio.conf`.

Open the file `/etc/mkinitcpio.conf`.

Find the line:

```MODULES=()```

and update it to include

```MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)```

Open the file `/etc/default/grub` and update the line

```GRUB_CMDLINE_LINUX=""```

to include

```GRUB_CMDLINE_LINUX="nvidia-drm.modeset=1"```

Run 

```grub-mkconfig -o /boot/grub/grub.cfg```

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

## Kernel Parameter for PAT table

# Disclaimer: Please Excuse my english. I will edit later on.
# My issue

I have a core i5 10400 system on 410 or 420 motherboard and gt 740 card. I have a Zr30w monitor that needs either display port or dvid to display 2560x1600. So I had to use the gt 740 as the motherboard only had vga, also the cpu was heating as my environment has ambient temprature in 35 deg C and higher. So I had to use the output from gt740 or buy a new card.

When I upgraded to Fedora 44, the nouveu driver was malfunctioning and my cpu was running hot like in 70s. I thought probably the noveau driver was not able work with xwayland and the  Kepler model card. So I had to use a X window system. So the only default option was i3 spin. So I installed Fedora 44 i3 spin.

But the nouveau driver + x11 + i3 session was crashing arbitrarily. So as a last resort I tried installing the legacy nvidia 470 driver on my system.




# Install the nvidia driver for legacy cards on fedora 44 or newer

## fix the sddm display manager to use x instead of wayland
```bash
sudo mkdir -p /etc/sddm.conf.d
sudo nano /etc/sddm.conf.d/10-x11.conf
# 10-x11.conf
[General]
DisplayServer=x11
InputMethod=

[X11]
ServerPath=/usr/bin/X
```

##remove the nvidia drivers if any that are present
```bash
#\* is necessary so that bash does not process the wild card. it should be passed to the the dnf system.

sudo dnf remove xorg-x11-drv-nvidia\* akmod\*

```
## Find out about the card that is installed
```bash
lspci | grep -iE 'VGA|3D|nvidia'
```

### Need to install the rpm fusion free and non free repos in fedora**

```bash
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm -y
```
### Install the nvidia driver

```bash
sudo dnf install xorg-x11-drv-nvidia-470xx akmod-nvidia-470xx
sudo dnf install xorg-x11-drv-nvidia-470xx-cuda # Required for nvidia-smi and CUDA support
sudo dnf install plasma-workspace-x11 xorg-x11-drivers xorg-x11-xinit # if you have kde plasma
```

# A VERY VERY important point at this stage is do not reboot the system after dnf says complete. Because the akmod system is compiling a new kernel( only module ?). I gave it 30 minutes. Then I restarted the system

# Another important point is that with the default nouveau driver, my x window system was crashing, causing me to relogin. I do not want the system to crash and initiate a new login while all the above is happening. So I stopped every thing. even did not login into an x session. Instead using Ctrl-Alst-(F3 or F4) I logged in into a terminal session while installing the above. 

## After login the next time check that the nvidia driver is active.
```bash
modinfo -F version nvidia # should show something with nvidia and also shows the version in it
lspci -k | grep -A 3 -i vga # shows the graphics card and the driver that is active for that card
xrandr --current ## check monitor resolution
nvidia-smi ## nvidia status # shows the active nvidia driver
```

I connect an earphne to an usb sound dongle. But there was no sound coming out of it as well as the light on the usb was constant and not flikering. flikering means the it was receiving sound data. like the light on the ethernet port of the pc. But the continuous light meant that it was stalled. 

## Fix the no sound after installing nvidia driver issue

The issue happens because:

The akmod system compiles a new kernel module. But if the kernel has updated, when installing the nvidia driver as a dependency it pulls in the latest kernel. So now the latest kernel is installed. But the akmod system does not properly go about downloading and installing the various component of the new kernel. I think it only installs the module for the nvidia driver. in my case it showed that the kernel-modules and kerl-modules-extra packages for the new kernel version were not installed. I firt tried to reinstall them assuming the new kernel installation started the process of installation but failed to do it properly, but it said they were not not installed. so I installed them. after that I had to do a modprobe to insert the snd-usb-audio module into the running kernel, then restart the sound system. Also I installed the pavucontrol application, it had detected my usb sound dongle and it was functioning fine. But I guess it also did another thing that it rewrote the sound devices configuration so that the usb sound card was selected for output in the sound system init scripts. And it worked. This is bash histry during the process. Also I used a Gemini conversation to guide me. A important thing about taking guidance from a LLM like Gemini is always verify what it says befor e making any important changes like changing the system configuration.
```bash
  972  wpctl status
  973  lsusb
  974  aplay -l
  975  alsamixer
  976  cat /proc/asound/cards
  977  sudo modprobe snd
  978  uname -r
  979  ls /lib/modules
  980  sudo modprobe snd-usb-audio
  981  ls /lib/modules
  982  ls /lib/modules/7.1.9-200.fc44.x86_64/
  983  ls /lib/modules/7.1.9-200.fc44.x86_64/extra/
  984  ls /lib/modules/7.1.9-200.fc44.x86_64/extra/nvidia-470xx/
  985  ls /lib/modules/7.1.9-200.fc44.x86_64/kernel/
  986  ls /lib/modules/7.1.9-200.fc44.x86_64/kernel/sound/
  987  ls /lib/modules/7.1.9-200.fc44.x86_64/kernel/sound/usb/
  988  sudo lspci -k
  989  sudo dnf install pavucontrol
  990  sudo dnf reinstall kernel-modules-$(uname -r) kernel-modules-extra-$(uname -r)
  991  sudo dnf install kernel-modules-$(uname -r) kernel-modules-extra-$(uname -r)
  992  sudo depmod -a
  993  sudo modprobe snd-usb-audio
  994  systemctl --user stop pipewire wireplumber pipewire-pulse
  995  rm -rf ~/.local/state/wireplumber/
  996  systemctl --user start pipewire wireplumber pipewire-pulse
  997  pavucontrol
  998  mv ~/Downloads/Gemini-_34.md ~/nvidia/docs/"how i fixed no sound after installing nvidia driver issue.md" 
  999  cd nvidia/docs/
 1000  history 30

```
## Explanation:

### Phase 1: Identifying the Core Disconnect (972–987)
* **Lines 972–976:** You verified hardware detection (`lsusb`, `aplay -l`, `cat /proc/asound/cards`) and PipeWire status (`wpctl status`), confirming the USB dongle was physically detected by USB bus enumeration but completely absent from ALSA sound card mappings.
* **Lines 977–981:** Attempting `sudo modprobe snd` and `sudo modprobe snd-usb-audio` failed with `FATAL: Module not found`. Checking `uname -r` against `/lib/modules` confirmed running kernel alignment (`7.1.9-200.fc44.x86_64`).
* **Lines 982–987:** You inspected the filesystem tree inside `/lib/modules/7.1.9-200.fc44.x86_64/kernel/sound/usb/`. Finding only third-party vendor directories (`line6`, `usx2y`) proved that `snd-usb-audio.ko.xz` was literally missing from your disk.

---

### Phase 2: Resolving the Missing Driver Packages (988–991)
* **Line 990:** Running `sudo dnf reinstall` failed with `Packages available, but not installed`, revealing that the package had never been fetched in the first place when the kernel upgraded alongside the Nvidia 470 driver build.
* **Line 991:** Switching to `sudo dnf install kernel-modules-$(uname -r) kernel-modules-extra-$(uname -r)` successfully pulled down and extracted the missing 106 MiB driver payload into `/lib/modules/`.

---

### Phase 3: Module Loading & Audio Stack Reset (992–997)
* **Line 992:** `sudo depmod -a` updated the kernel's binary module dependency tree (`modules.dep.bin`).
* **Line 993:** `sudo modprobe snd-usb-audio` executed silently without errors, dynamically loading the C-Media audio driver into active system memory.
* **Lines 994–996:** Stopping PipeWire and wiping `~/.local/state/wireplumber/` cleared the cached hardware topology (which was stuck on **Dummy Output**), forcing WirePlumber to rescale and query active ALSA nodes upon restart.
* **Line 997:** Launching `pavucontrol` as a non-root user allowed PipeWire to expose the C-Media DAC interfaces directly to your session.

---

---
icon: debian
---


# Setup (Debian)

Officially, asusctl isn't supported on Debian. While this won’t stop you from running Debian on your laptop, you might need to use other software that can partially do the same job.
The main problem is updates. If you have a newer laptop, there’s a good chance some of your hardware might not be fully supported on Debian, things like your keyboard, trackpad, or GPU might not work properly, or at all, because of older packages and kernels. For that reason, it’s recommended to use a distro that’s updated more frequently, such as Fedora, Tumbleweed, or Arch.

{% stepper %}

{% step %}

## 1. Updates:

After installation, it’s crucial to update the system to ensure all packages are up-to-date.

```bash
sudo apt update && sudo apt upgrade
```

{% endstep %}

{% step %}

## 2. Driver's:

By default, most drivers (e.g., for Intel, AMD, and other hardware) are included in the Linux kernel. However, **Nvidia dGPU drivers must be installed separately.**

<details>
<summary>Debian(Trixie):</summary>

To install the NVIDIA driver on Debian, you’ll need to add the non-free  sources.

First, create a backup of the sources file in case something goes wrong:

First create a backup of the sources file in case something goes wrong:
```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
```

Then, edit the sources file:
```bash
sudo nano /etc/apt/sources.list
```

```bash
deb http://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware

deb http://deb.debian.org/debian-security/ trixie-security main contrib non-free non-free-firmware deb-src
deb-src http://deb.debian.org/debian-security/ trixie-security main contrib non-free non-free-firmware deb

deb http://deb.debian.org/debian/ trixie-updates main contrib non-free non-free-firmware deb-src
deb-src http://deb.debian.org/debian/ trixie-updates main contrib non-free non-free-firmware
``` 

**The following links already exist in the sources section, but components like `non-free` and `non-free-firmware` may be missing. Simply compare the existing entries and add any missing components, nothing else needs to be changed. If that’s unclear, you can instead comment out the existing sources and copy these updated ones to the end of the file.**


 After editing the file update your system with:
```bash
sudo apt update
```

Then, if anything breaks after adding the new entries, you can restore the original file with:
```bash
sudo cp /etc/apt/sources.list.bak /etc/apt/sources.list
```

Now install the `nvidia-detect` package along with the dependencies for the driver: the driver:
```bash
sudo apt install nvidia-detect linux-headers-amd64
```

After that, simply launch `nvidia-detect` from the terminal and install the recommended NVIDIA driver.

```bash
sudo apt install nvidia-driver-full
```

Also, install and enable the GPU switching wrapper for Debian.
```bash
sudo apt install switcheroo-control && systemctl enable switcheroo-control --now
```

</details>

<details>

<summary>Ubuntu/Mint:</summary>

Use the built-in **Driver Manager** or **Software & Updates > Additional Drivers**. Ensure that proprietary drivers (not Nouveau) are selected.

</details>


{% hint style="warning" %}
**Important:** Set GPU mode to *Hybrid* or *Ultimate* in the Windows before installation or through supergfxctl, or the Driver installer might not detect the GPU.
{% endhint %}


{% endstep %}

{% step %}

## 3. Flatpak:

If your distro doesn’t come with Flatpak by default, you can add Flatpak with the following command. If your distro already has Flatpak enabled, you can skip this step.

```bash
sudo apt install flatpak
sudo apt install gnome-software-plugin-flatpak #For Gnome
sudo apt install plasma-discover-backend-flatpak #For KDE
```

Then, add the Flathub repository:

```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```
{% endstep %}

{% step %}

## 4. Asus Software:
`asusctl` is not officially supported or distributed for Debian-based distributions, so you have two options: use ghelper-linux, a project that brings G-Helper to Linux, or manually compile and install asusctl.

<details><summary>ghelper-Linux</summary>

`ghelper-linux` is a recreation of `ghelper`, but for Linux. It looks and ‘functions’ like ghelper. It was created for Debian-based distros, as they are not supported by `asusctl`, but it can be used on other distros as well. To install `ghelper-linux`, run the following command in the terminal.

```bash
 curl -sL https://raw.githubusercontent.com/utajum/g-helper-linux/master/install/install.sh | sudo bash
 ```

It will download it and set it to run on boot. After that, you can run `helper` in the terminal at any time, and it will also appear as a tray icon.

{% hint style="warning" %}
This project **was not** created by or affiliated with [seerge/g-helper](https://github.com/seerge/g-helper). It is maintained by [utajum](https://github.com/utajum/g-helper-linux). If you encounter any issues, please report them to [utajum](https://github.com/utajum/).
This project is relatively new; use at your own risk.
{% endhint %}

</details>

<details>
 
<summary>Manual Asusctl/Supergfxctl Build</summary>

Install the following build dependencies.

```bash
sudo apt install -y build-essential git cmake pkg-config libpci-dev libsysfs-dev libudev-dev \
libboost-dev libgtk-3-dev libglib2.0-dev libseat-dev
```

Install Rust (Cargo):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Configure the environment:

```bash
. "$HOME/.cargo/env"
```

### 4.2 Installing `asusctl`

1. Clone the repository or download the latest release.
2. Extract it and open a terminal inside the `asusctl` folder.
3. Run:

```bash
make && sudo make install
```

{% hint style="info" %}
This software requires **Wayland.** It will not work under X11.

Icons may appear missing for the first few reboots, this is expected.
{% endhint %}

</details>

### Hotkeys:

{% hint style="info" %}
Some hotkey functions are controlled at the BIOS level and cannot be remapped. To check if a hotkey can be remapped, try creating a shortcut. If the input is detected, remapping is possible.
{% endhint %}

<details><summary>GNOME</summary>
Go the following:
Settings > Keyboard > View and Customize Shortcuts > Custom Shortcuts

![](/Images/GNOME/KBD-1.png)

Then, click Add a Shortcut.

![](/Images/GNOME/KBD-2.png)

![](/Images/GNOME/KBD-3.png)

Next, enter the command in the Command field. For the shortcut, click Set Shortcut and press the hotkey you want to assign. After that, give your shortcut a name, and finally, click Add. The shortcut should now work normally.
</details>

<details><summary>KDE</summary>

Go to Settings > Keyboard > Shortcuts and click Add New (Command or Script).

![](/Images/KDE/KBD-1.png)

Enter the command and assign a name for the hotkey.

![](/Images/KDE/KBD-2.png)

Locate the command you just added in the Command section, then click Add under Custom Shortcuts.

![](/Images/KDE/KBD-3.png)

Assign the key combination you want, then click Apply.

![](/Images/KDE/KBD-4.png)
</details>


### Commands:

| Command:                        | Action:
|---------------------------------|-----------------------------|
| rog-control-center              | Launch the GUI for asusctl. |
| asusctl aura effect --next-mode | Toggle Aura Effect.         |
| asusctl profile next            | Change power profile.       |


{% endstep %}

{% step %}

{% endstepper %}

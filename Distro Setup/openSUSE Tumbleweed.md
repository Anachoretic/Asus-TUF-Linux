---
title: openSUSE Tumbleweed
icon: suse
---


# Tumbleweed Post Install:
{% stepper %}

{% step %}

## 1. Update: 

After installation, perform an update to ensure you’re on the latest version of Tumbleweed.

```bash
sudo zypper refresh && sudo zypper dup
```

While you can update the system using `gnome-software` or `discover`, it’s not recommended. These tools can’t reliably handle conflicts or errors, so it’s better to perform updates through the terminal instead.

{% hint style="info" %} On Tumbleweed, the correct way to update the system is by running `zypper dup` (or dist-upgrade), as it upgrades your system to the latest snapshot, replacing, adding, or removing packages as needed. In contrast, `zypper up` (or update) only updates already installed packages without performing a full snapshot upgrade. {% endhint %}

{% endstep %}

{% step %}

## 2. Zypper Config: 

Edit the Zypper config and add the following lines at the end of the file:

```bash
sudo nano /etc/zypp/zypp.conf
```

Add the following lines to the file:

```bash
download.max_concurrent_connections = 10
```

This sets the maximum number of concurrent downloads to 10.

Optional Command:
This isn’t really necessary, but you may choose to add it:

```bash
solver.onlyRequires = true
```

This skips all the recommended packages that aren’t strictly required.

{% endstep %}

{% step %}

## 3. System Snapshot: 

Before proceeding with other steps, it’s recommended to create a snapshot of the current system. If something breaks, you can quickly load the snapshot to restore the system to its previous state.

```bash
sudo su

snapper create -t pre -d "Before Changes"
```

Make sure to list all snapshots to verify that the snapshot was created:

```bash
snapper list
```

### To restore a previous snapshot:
First, list all available snapshots:

```bash
snapper list
```

Now, find the snapshot with the same description you added while creating it, then note the ID for it. The starting number is the ID of the snapshot:

Then run the following command:
```bash
snapper rollback <snapshot-number>

Example:
snapper rollback 12
```

{% endstep %}

{% step %}

## 4. Drivers:

All drivers are included in the kernel, so you generally don’t need to install anything extra like you do on Windows. The only exception is if you have an NVIDIA dGPU, since those drivers aren’t included by default and must be installed manually. Drivers for AMD and Intel GPUs are baked into the kernel, so you typically won’t need to do anything for them.

First, add the repository for the NVIDIA drivers:
```bash
sudo zypper install openSUSE-repos-Tumbleweed-NVIDIA && sudo zypper ref
```
**After adding the repo, you will likely get a popup asking if you want to import the GPG key. Accept it and continue.**


**To keep it short, there are two types of NVIDIA drivers: the `open kernel module` and the `proprietary` driver.**
For GPUs based on the Turing architecture or newer, it’s recommended to use the open kernel module. For Blackwell and newer cards, you must use the open kernel module, as the proprietary driver doesn’t support them.

For Turing, Ampere, Ada Lovelace, and Hopper GPUs, the open kernel module is strongly recommended. For Pascal GPUs, you should use the proprietary driver only, since the newer module isn’t compatible. Performance is essentially the same between both driver types.

{% hint style="info" %} The NVIDIA Open Kernel Module and the open-source Nouveau driver are completely different; don’t mix them up. {% endhint %}

You can compare your GPU architecture in the chart below:

| **GPU Generation**          | **Architecture** |
|-----------------------------|------------------|
| RTX 50 Series Laptop GPU    | Blackwell        |
| RTX 40 Series Laptop GPU    | Ada Lovelace     |
| RTX 30 Series Laptop GPU    | Ampere           |
| RTX 20 Series Laptop GPU    | Turing           |
| GTX 16 Series               | Turing           |
| GTX 10 Series               | Pascal           |


### 4.1. Open Kernel Module:

```bash
zypper in nvidia-open-driver-G07-signed-kmp-meta
```

### 4.2. Proprietary Drivers:
```bash
sudo zypper in nvidia-driver-G06-kmp-default
```

After installing the drivers, simply reboot the system and verify that they’re being used by running `nvidia-smi`.


{% hint style="info" %} For Secure Boot setup and driver troubleshooting, refer to the [openSUSE Tumbleweed wiki page](https://en.opensuse.org/SDB:NVIDIA_drivers). {% endhint %}


{% endstep %}

{% step %}

## 5. Asus Software:
The ASUS-specific software for Tumbleweed is hosted on the COPR repository, so you will need to add the COPR repo to download it. Add the repository using the following command. If you are prompted to accept the GPG key for the repository, accept it.

```bash
sudo zypper install --plus-repo 'https://repos.fyralabs.com/tuatara-$releasever' tuatara-release


```

Then download the following packages:
```bash
sudo zypper refresh
sudo zypper install --allow-vendor-change asusctl
```


### 5.1 Fix Hotkeys:

Some hotkeys are BIOS-level and can’t be remapped.

{% hint style="info" %} To test remap capability: press the key while adding a shortcut. If nothing registers, it can't be reassigned. {% endhint %}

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

| Command:                        | Action:
|---------------------------------|-----------------------------|
| rog-control-center              | Launch the GUI for asusctl. |
| asusctl aura effect --next-mode | Toggle Aura Effect.         |
| asusctl profile next            | Change power profile.       |

{% endstep %}

{% step %}

## 6. Power Managemnt:
Tumbleweed includes tuned by default, but it doesn’t work well with asusctl. It’s to let asusctl handle the power profiles instead, since it works better and supports the existing Fn+F5 power hotkey.

```bash
sudo zypper rm tuned
```

If you already have power-profiles-daemon installed then you can disable it by running the following command:
```bash
sudo systemctl disable --now power-profiles-daemon.service
```

{% endstep %}

{% step %}

## 7. Codecs:
Due to licensing restrictions, Tumbleweed does not ship with proprietary codecs. For most use cases, the built-in codecs should be sufficient. If they are not, you can run the following command to install all proprietary codecs.

```bash
sudo zypper in opi 
sudo opi
```
{% hint style="info" %} If you only need codecs to play or record videos, consider getting the Flatpak version of VLC or OBS instead of adding this repository.{% endhint %}

{% endstep %}

{% step %}


## 8. Optional Stuff:
### 8.1 Firefox branding:
By default, Firefox comes customized with openSUSE branding, which can be helpful as it adds many resources to your bookmarks. If you prefer the “default” Firefox without these additions, follow the steps below:
```bash
sudo zypper rm firefox MozillaFirefox-branding-openSUSE
```

Then reinstall Firefox with the upstream branding:
```bash
sudo zypper in firefox MozillaFirefox-branding-upstream
```


### 8.2 Package Kit:
Sometimes when you try to use `zypper`, you might get a popup saying it is being used by `PackageKit` and asking if you want to quit PackageKit. Zypper will usually become available after a short time. However, if it’s annoying, you can remove PackageKit, but note that doing so will disable the ability to download packages from other repositories (excluding Flatpak) using software stores like GNOME Software or Discover or you can just disable it without removing it.

```bash
sudo zypper rm PackageKit
```
or

```bash
sudo systemctl disable --now packagekit && sudo systemctl mask packagekit
```

{% endstep %}

{% endstepper %}

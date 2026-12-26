<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/nimtoo-logo-dark.png">
    <img src="logo/nimtoo-logo.png" alt="Nimtoo Linux" width="380">
  </picture>
</p>

<h1 align="center">Installing Nimtoo Linux</h1>

<p align="center"><b>The Art of Source Distros</b></p>

<p align="center">
  <a href="#chapter-1-introduction">Introduction</a> ·
  <a href="#chapter-2-the-live-usb">Live USB</a> ·
  <a href="#chapter-3-the-disks">Disks</a> ·
  <a href="#chapter-4-the-stage-file">Stage file</a> ·
  <a href="#chapter-5-becoming-nimtoo">Becoming Nimtoo</a> ·
  <a href="#chapter-6-do-not-skip-this">Do not skip</a> ·
  <a href="#chapter-7-welcome-to-nimtoo">Welcome</a>
</p>

---

## Chapter 0: Installing or updating

### 0.1 Installing

New here? Go straight to Chapter 1.

### 0.2 Updating

Already on v0.2 or newer? One command, as root, updates your whole system:

```bash
nimctl update
```

### 0.3 Updating from v0.1

v0.1 doesn't have that command yet, so you need to do this once, as root. Download the new Nimtoo kit:

```bash
curl -LO https://github.com/NimomoRepo/Nimtoo-Linux/releases/latest/download/nimtoo-kit.tar.xz
```

Unpack it and update your system !

```bash
tar xpf nimtoo-kit.tar.xz -C / && nimctl update
```

**Optional:** get the Nimtoo theme for GRUB:

```bash
nimctl boot
```

> [!NOTE]
> If it says that new versions of settings files are waiting, run `lotus settings` to choose which ones to keep.

---

## Chapter 1: Introduction

### 1.1 What is it?

Nimtoo Linux is a mix of Exherbo and Gentoo Linux. It takes elements from both to make what I think is the perfect source-based distribution.

### 1.2 How to install it?

The installation is fairly easy, and this guide goes through everything you need for a working Nimtoo Linux system.

| You need | |
|---|---|
| **Computer** | A 64-bit PC or virtual machine |
| **Disk** | 30 GB or more |
| **Internet** | Ethernet is the easiest |
| **USB stick** | For the live system |
| **Patience** | It's a source distro, things get compiled ! |

> [!WARNING]
> Nimtoo is in early development. Try it in a virtual machine first !

---

## Chapter 2: The live USB

### 2.1 Choosing a live system

You can install Nimtoo Linux from any 64-bit Linux live USB. I prefer the [Gentoo minimal install media](https://www.gentoo.org/downloads/) or the [Arch install media](https://archlinux.org/download/).

This guide uses the Gentoo minimal install media.

### 2.2 Making the USB stick

I recommend [Ventoy](https://www.ventoy.net/): you just drop the ISO on the stick. You can also burn the ISO with:

- **Windows:** [Rufus](https://rufus.ie/)
- **Linux:** `dd` (see `man dd` for the full syntax)

### 2.3 Booting it

1. Plug the USB stick into the PC that will get Nimtoo Linux.
2. Start or reboot it, and press your boot menu key (it depends on your motherboard).
3. Select the USB stick.

> [!TIP]
> If the PC refuses to start from the stick, or Nimtoo doesn't start later, turn off **Secure Boot** in the UEFI settings.

You need to be root for everything that follows. On the Gentoo and Arch media you already are. Anywhere else:

```bash
sudo -i
```

**UEFI or Legacy BIOS?** Some steps are different, so check which one you started with:

```bash
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "Legacy BIOS"
```

---

## Chapter 3: The disks

### 3.1 Partitioning

Find your disk. It is usually `sda`, `vda` or `nvme0n1`:

```bash
lsblk
```

> [!CAUTION]
> The next steps **delete everything** on the disk you choose, and there is no way back. Check the name twice !

Open the disk in `cfdisk`:

```bash
cfdisk /dev/the-disk-to-be-partitioned
```

In this menu, delete every partition and make these three. You could try to dual-boot, but I do not recommend it.

| Partition | Size | UEFI (choose **GPT**) | Legacy BIOS (choose **DOS / MBR**) |
|---|---|---|---|
| `/dev/sda1` | 1 GiB | Type **EFI System** | Type **Linux**, marked **Bootable** |
| `/dev/sda2` | About your amount of RAM | Type **Linux swap** | Type **Linux swap** |
| `/dev/sda3` | The rest of the disk | Type **Linux filesystem** | Type **Linux** |

Choose **Write**, type `yes`, then **Quit**.

> [!NOTE]
> This guide uses `/dev/sda`. Change it to your own disk **everywhere**. On NVMe disks the partitions have a `p`: `/dev/nvme0n1p1`, `/dev/nvme0n1p2` and `/dev/nvme0n1p3`.

### 3.2 Making the filesystems

The first partition, for **UEFI**:

```bash
mkfs.vfat -F 32 /dev/sda1
```

Or for **Legacy BIOS**:

```bash
mkfs.ext4 /dev/sda1
```

The other two, for everyone:

```bash
mkswap /dev/sda2
```

```bash
mkfs.ext4 /dev/sda3
```

> [!TIP]
> If you would rather have another filesystem for `/dev/sda3`, such as XFS, use its own command here instead (`mkfs.xfs`).

### 3.3 Mounting them

This is the easy step !

```bash
mkdir -p /mnt/nimtoo && mount /dev/sda3 /mnt/nimtoo
```

For **UEFI**:

```bash
mkdir -p /mnt/nimtoo/efi && mount /dev/sda1 /mnt/nimtoo/efi
```

Or for **Legacy BIOS**:

```bash
mkdir -p /mnt/nimtoo/boot && mount /dev/sda1 /mnt/nimtoo/boot
```

Then, for everyone:

```bash
swapon /dev/sda2
```

Check that everything is in its place, in the `MOUNTPOINTS` column:

```bash
lsblk
```

---

## Chapter 4: The stage file

You will first install the stage file of Gentoo Linux, straight from Gentoo. In the next chapter, it becomes Nimtoo Linux !

### 4.1 Downloading

```bash
cd /mnt/nimtoo
```

And now the long command. It finds the newest stage file:

```bash
G=https://distfiles.gentoo.org/releases/amd64/autobuilds; T=$(curl -s $G/latest-stage3-amd64-desktop-openrc.txt | grep -o '^[^ ]*\.tar\.xz')
```

Download it with its checksum:

```bash
curl -O $G/$T -O $G/$T.sha256
```

Compare the checksum. It must say **OK** (a warning about "improperly formatted" lines is normal):

```bash
sha256sum --ignore-missing -c stage3-*.sha256
```

Download the Nimtoo kit:

```bash
curl -LO https://github.com/NimomoRepo/Nimtoo-Linux/releases/latest/download/nimtoo-kit.tar.xz
```

### 4.2 Extracting

The stage file first:

```bash
tar xpf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner
```

Then the Nimtoo kit, on top of it:

```bash
tar xpf nimtoo-kit.tar.xz
```

*Optional:* remove the files you downloaded:

```bash
rm stage3-*.tar.xz* nimtoo-kit.tar.xz
```

### 4.3 Going inside

Copy the network information to the new system:

```bash
cp -L /etc/resolv.conf /mnt/nimtoo/etc/
```

And finally, go inside:

```bash
arch-chroot /mnt/nimtoo /bin/bash -l
```

<details>
<summary><b>The arch-chroot command is not found?</b></summary>
<br>

Then do the same by hand:

```bash
for d in dev sys; do mount --rbind /$d /mnt/nimtoo/$d; mount --make-rslave /mnt/nimtoo/$d; done; mount -t proc proc /mnt/nimtoo/proc; mount -t tmpfs tmpfs /mnt/nimtoo/run
```

```bash
chroot /mnt/nimtoo /bin/bash -l
```

</details>

---

## Chapter 5: Becoming Nimtoo

### 5.1 Converting to Nimtoo Linux

This is where a Gentoo installation would go on with editing files. On Nimtoo Linux, it's one command:

```bash
nimctl convert nimtoo
```

It shows what will change and asks **yes or no**. If something goes wrong, like the internet dropping, run it again and it carries on.

> [!IMPORTANT]
> This is permanent: there is no command to turn it back into Gentoo.

Then load your new prompt:

```bash
source /etc/profile
```

### 5.2 Kernel and boot menu

Installing the kernel is very simple. This is Gentoo's ready-made one, so there's nothing to configure:

```bash
lotus build gentoo-kernel-bin sys-boot/grub
```

You can also build your own kernel: Zen, CachyOS, git sources, it's up to you.

The firmware is **very** recommended on a real PC, for Wi-Fi and graphics:

```bash
lotus build linux-firmware
```

### 5.3 Fstab

The fstab tells the system where your partitions are. You can write it yourself, or let `genfstab` do it:

```bash
lotus build genfstab
```

```bash
genfstab -U / > /etc/fstab
```

Take a look: your three partitions should be in there.

```bash
cat /etc/fstab
```

### 5.4 Installing the boot menu

Install it, for **UEFI**:

```bash
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=Nimtoo
```

Or for **Legacy BIOS**. Here you give the whole disk, not a partition:

```bash
grub-install --target=i386-pc /dev/sda
```

Then, for everyone:

```bash
nimctl boot
```

---

## Chapter 6: DO NOT SKIP THIS

### 6.1 Root password

Without it, you will be locked out !

```bash
passwd
```

### 6.2 Your own user

Change `yourname` in both places:

```bash
useradd -m -G wheel,audio,video -s /bin/bash yourname && passwd yourname
```

You may also want `sudo`, so your user can do root things:

```bash
lotus build sudo
```

```bash
visudo
```

Remove the `# ` in front of this line, then save:

```
%wheel ALL=(ALL:ALL) ALL
```

### 6.3 Networking

Pick **one** of these two.

**Ethernet**, the simple way:

```bash
rc-update add dhcpcd default
```

**Wi-Fi**, or if you want a desktop later: NetworkManager. Mind the capitals in the second command:

```bash
lotus build networkmanager
```

```bash
rc-update add NetworkManager default
```

### 6.4 Time zone

All the choices are in `/usr/share/zoneinfo`:

```bash
ln -sf ../usr/share/zoneinfo/Europe/Paris /etc/localtime
```

### 6.5 Language

Open the list and remove the `# ` in front of your language, such as `fr_FR` or `en_US`:

```bash
nano /etc/locale.gen
```

```bash
locale-gen
```

> [!NOTE]
> Choose at least one ! Otherwise `locale-gen` builds every language in the world, which takes very long.

Now see the list, and choose yours by its number:

```bash
eselect locale list
```

```bash
eselect locale set 4
```

### 6.6 THE END

Nimtoo Linux should be bootable. Leave the new system:

```bash
exit
```

```bash
cd / && umount -R /mnt/nimtoo && reboot
```

Take out the USB stick, and the leaf should greet you.

---

## Chapter 7: Welcome to Nimtoo

### 7.1 Staying up to date

One command updates everything: Nimtoo, Lotus, your packages, the kernel and the boot menu.

```bash
nimctl update
```

It never overwrites settings you changed. If new versions of them are waiting, it says so, and this lets you choose:

```bash
lotus settings
```

### 7.2 Installing things

Just say what you want:

| Command | What it does |
|---|---|
| `lotus search firefox` | Finds a program |
| `lotus solve firefox` | Shows the plan, changes nothing |
| `lotus build firefox with wayland` | Compiles and installs it |
| `lotus remove firefox` | Uninstalls it |
| `lotus help` | Shows everything else |
| `nimfetch` | Shows off your Nimtoo |
| `lotus look` | Changes how Lotus looks |

Nimtoo doesn't choose a desktop for you. That choice is yours !

### 7.3 Enjoy !

You have successfully installed Nimtoo Linux. Now... go have fun !

---

<p align="center"><sub>Built on <a href="https://www.gentoo.org">Gentoo</a> and <a href="https://paludis.exherbo.org">Paludis</a>. Thank you to both.</sub></p>

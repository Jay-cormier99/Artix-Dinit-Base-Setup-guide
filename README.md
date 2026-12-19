# Artix Linux – Base + Dinit Installation

Clean, step-by-step guide for installing Artix Linux with the **dinit** init system on a BIOS-booted VM (`/dev/vda`).

## Prerequisites

- Artix live ISO booted in a VM
- Installation disk attached as `/dev/vda`
- Internet connection (or Wi-Fi configured via `nmtui`)

---

## Step 1. Boot the Artix Live ISO

At the login prompt:

```text
artix-live login: root
Password: artix
```

You should now be logged in as root.

## Step 2. Verify Your Disk and Boot Mode

Run:

```bash
lsblk
```

You should see your installation disk, probably `/dev/vda`.

Check the boot mode:

```bash
test -d /sys/firmware/efi && echo UEFI || echo BIOS
```

For this guide, the result must be:

```text
BIOS
```

If it says `UEFI`, **stop** — the bootloader instructions will be different.

## Step 3. Partition the Disk

Start `fdisk`:

```bash
fdisk /dev/vda
```

Enter these commands one at a time:

```text
o
n
p
1
[press Enter]
[press Enter]
w
```

Explanation:

- `o` creates a new DOS/MBR partition table.
- `n` creates a partition.
- `p` selects primary.
- `1` selects partition number 1.
- First sector: press Enter.
- Last sector: press Enter to use the remaining disk.
- `w` writes the changes.

You now have `/dev/vda1`.

## Step 4. Format the Partition

Run:

```bash
mkfs.ext4 /dev/vda1
```

This creates the ext4 filesystem.

## Step 5. Mount the Partition

Mount it as the root of your new Linux installation:

```bash
mkdir -p /mnt
mount /dev/vda1 /mnt
```

Check:

```bash
lsblk -f
findmnt /mnt
```

You should see `/dev/vda1` mounted at `/mnt`.

> **Important:** We are using `/mnt` rather than `/mnt/data` because this partition will contain the entire operating system.

## Step 6. Check Your Internet Connection

Run:

```bash
ping -c 3 artixlinux.org
```

If connected, you should receive replies.

If you're using Wi-Fi, you can try:

```bash
nmtui
```

Select **Activate a connection** and connect to your network.

## Step 7. Install Artix Base with Dinit

Run this command:

```bash
basestrap /mnt base base-devel dinit dinit-rc elogind-dinit linux linux-firmware grub networkmanager networkmanager-dinit dbus-dinit nano sudo
```

This installs:

| Package | Purpose |
| --- | --- |
| `base` | Essential system |
| `base-devel` | Development tools |
| `dinit` | Init system |
| `dinit-rc` | Dinit service definitions |
| `elogind-dinit` | Login/session management |
| `linux` | Linux kernel |
| `linux-firmware` | Hardware firmware |
| `grub` | Bootloader |
| `networkmanager` | Network management |
| `networkmanager-dinit` | NetworkManager Dinit service |
| `dbus-dinit` | D-Bus service integration |
| `nano` | Text editor |
| `sudo` | Administrator privileges |

Wait for the installation to finish.

## Step 8. Generate fstab

Run:

```bash
fstabgen -U /mnt > /mnt/etc/fstab
```

Check the result:

```bash
cat /mnt/etc/fstab
```

You should see an entry for your root partition, mounted at `/`.

> Don't manually create an fstab entry using `blkid`. This command handles it automatically.

## Step 9. Enter Your New Artix Installation

Run:

```bash
artix-chroot /mnt
```

You are now inside your newly installed Artix system.

---

## Configure Artix

The following commands are all run inside the chroot.

## Step 10. Set Your Timezone

> **Note:** This example sets `America/Moncton`. Change the zone to your own (e.g. `Europe/Bucharest`) if needed — the rest of the steps are unaffected.

```bash
ln -sf /usr/share/zoneinfo/America/Moncton /etc/localtime
hwclock --systohc
```

## Step 11. Configure Your Language

Open the locale configuration:

```bash
echo "en_US.UTF-8 UTF-8" > /etc/locale.gen
```

Generate the locale:

```bash
locale-gen
```

Set the default language:

```bash
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

## Step 12. Set Your Hostname

For example, let's call the computer `artix`.

```bash
echo artix > /etc/hostname
```

Configure hosts:

```bash
nano /etc/hosts
```

Enter:

```text
127.0.0.1 localhost
::1 localhost
127.0.1.1 artix.localdomain artix
```

Save and exit.

## Step 13. Set Your Root Password

Run:

```bash
passwd
```

Enter your new password twice.

## Step 14. Create a Normal User

Replace `yourname` with your preferred username.

```bash
useradd -m -G wheel -s /bin/bash yourname
```

Set the password:

```bash
passwd yourname
```

Enable sudo for your user:

```bash
EDITOR=nano visudo
```

Find:

```text
# %wheel ALL=(ALL:ALL) ALL
```

Remove the `#`:

```text
%wheel ALL=(ALL:ALL) ALL
```

Save and exit.

## Step 15. Enable Dinit Services

This is important: we want networking and session management to start automatically when Artix boots.

Run these commands:

```bash
dinitctl --offline enable dbus
dinitctl --offline enable elogind
dinitctl --offline enable NetworkManager
```

The `--offline` option enables services without needing the installed system to be booted.

## Step 16. Install GRUB

Because we're using BIOS boot, run:

```bash
grub-install --target=i386-pc /dev/vda
```

Then generate the GRUB configuration:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

Check that the commands finish without errors.

## Step 17. Finish Installation

Exit the chroot:

```bash
exit
```

Unmount the installation:

```bash
umount -R /mnt
```

Synchronize disk writes:

```bash
sync
```

Reboot:

```bash
reboot
```

Remove the installation ISO from your VM's virtual CD/DVD drive so it boots from the virtual hard disk.

---

## What You Should Have After Reboot

Your Artix installation, with this target configuration:

| Component | Configuration |
| --- | --- |
| Distribution | Artix Linux |
| Installation | Base |
| Init system | Dinit |
| Boot mode | BIOS |
| Bootloader | GRUB |
| Filesystem | ext4 |
| Disk | `/dev/vda` |
| Root partition | `/dev/vda1` |
| Networking | NetworkManager |
| Desktop | None (command line) |

Once booted, log in with the username and password you created.

### Check Your Init System

```bash
ps -p 1 -o comm=
```

It should report:

```text
dinit
```

### Check Networking

```bash
ping -c 3 artixlinux.org
```

### Check Your Disk

```bash
lsblk -f
```

## Post-Install

Install additional utilities and fully update the system:

```bash
sudo pacman -S inetutils
sudo pacman -Syyu
```

## Installation References

- [Artix Linux installation wiki](https://wiki.artixlinux.org/Main/Installation)
- [Artix Dinit documentation](https://wiki.artixlinux.org/Main/Dinit)
- [Artix installation walkthrough](https://wiki.artixlinux.org/Main/InstallationWalkthrough)

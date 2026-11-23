# Installation

[Italiano](Installazione)

## Requirements

- UEFI PC with virtualization enabled in the BIOS (Intel VT-x / AMD-V).
- USB stick with the `nixos-graphical-26.05...-x86_64-linux.iso` image
  ([download](https://nixos.org/download/))
  (write it with Rufus in **DD** mode, or with Ventoy/balenaEtcher).
- Internet connection during the installation.
- For AD: the domain name, an account allowed to join computers, DNS pointing
  to the domain controllers.
- On the git server: a **private, empty** repository for the PC, e.g.
  `nix_workstation_pc01` (not a fork of the generic one).

## 1. Base system

1. Boot from the USB stick and choose the graphical entry.
2. Start the graphical installer (Calamares):
   - language, keyboard and time zone as needed;
   - desktop: **KDE Plasma** (or "no desktop": it is installed by the configuration anyway);
   - partitioning: "Erase disk" (EFI + ext4 root) or as you prefer;
   - create any temporary user (**it will be removed**, see below).
3. Reboot and log in with the temporary user.

<details>
<summary>Alternative: manual installation from a terminal</summary>

```bash
sudo -i
# WARNING: erases /dev/nvme0n1 (check with lsblk!)
parted /dev/nvme0n1 -- mklabel gpt
parted /dev/nvme0n1 -- mkpart ESP fat32 1MiB 1GiB
parted /dev/nvme0n1 -- set 1 esp on
parted /dev/nvme0n1 -- mkpart root ext4 1GiB 100%
mkfs.fat -F 32 -n BOOT /dev/nvme0n1p1
mkfs.ext4 -L nixos /dev/nvme0n1p2
mount /dev/disk/by-label/nixos /mnt
mkdir -p /mnt/boot && mount -o umask=077 /dev/disk/by-label/BOOT /mnt/boot
nixos-generate-config --root /mnt
nixos-install
reboot
```
Then continue from step 2 on the installed system.
</details>

## 2. PC configuration

Run the wizard: it creates the PC repository from the `hosts/workstation`
template, applies the configuration and pushes it to the server. Details in
[New PC](en-New-PC).

Copy the address of the repository (*Code* or *Clone* button of its main page,
not the one of this wiki) and
paste it when the command asks for it: `install.sh` reads it from the clone and
suggests it to the wizard as the generic repository.

```bash
read -rp "Repository address: " URL && nix-shell -p git --run "git clone '$URL' ~/nix_workstation" && sudo ~/nix_workstation/install.sh
```

The first build downloads several GB: Proxmox VE comes prebuilt from the
[proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos) cache (`cache.saumon.network`), while SolidCraft is compiled
on the PC (about 30 minutes; see [References](en-References#locally-compiled-components)). If `nixos-rebuild` fails the system stays the installer one: the
full error is in `/root/rebuild.log`. **Reboot only if it succeeded.**

> **Users:** the configuration uses `users.mutableUsers = false`: only the
> declared users exist. The installer's temporary user **disappears**. After
> the reboot, log in with the local administrator chosen in the wizard.

## 3. After the reboot

1. Join the domain: `sudo ad-join administrator` → [Active Directory](en-Active-Directory).
2. Graphics driver: `sudo driver-check` and paste the suggested block into
   `/etc/nixos/hosts/<pc>/default.nix` → [Drivers and firmware](en-Drivers-and-firmware).
3. `sudo config-update`: applies and pushes the change to the server.

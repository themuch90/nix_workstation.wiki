# nix_workstation

[Italiano](Home) · **English**

> **Notice: experimental project, not recommended for production use.**
> Proxmox VE is provided by [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos),
> a community project under development and not supported by Proxmox Server
> Solutions. Use this configuration on test machines or where downtime is
> acceptable, with backups of data and VMs.

Modular [NixOS](https://nixos.org) configuration for business workstations:
Active Directory, KDE Plasma, office applications, Proxmox VE with a dedicated
VM network, and VM Station (RDP/SSH consoles in the style of VMware
Workstation).

The `nix_workstation` repository is **generic**: it contains the modules and
the `hosts/workstation` template, no data of a specific machine. Each PC has a
**private** repository (`nix_workstation_<pc>`) that uses the generic one as
the `base` flake input.

## Getting started

| Goal | Page |
|---|---|
| install a new PC | [Installation](en-Installation) → [New PC](en-New-PC) |
| repository layout | [PC repository](en-PC-repository) |
| maintain the configuration | [Maintenance](en-Maintenance) |
| update packages and configuration | [Updates](en-Updates) |
| management menu | [nix-tools](en-nix-tools) |
| change an option | [Structure and modules](en-Structure-and-modules), [Common changes](en-Common-changes) |
| external components and their source | [References](en-References) |

## Features

| Area | Description | Page |
|---|---|---|
| Base | UEFI boot, NetworkManager with VPN, localization, flakes, automatic cleanup | [Structure and modules](en-Structure-and-modules) |
| Local user | local administrator with sudo | [Common changes](en-Common-changes) |
| Active Directory | domain join, AD logins also offline, sudo for Domain Admins | [Active Directory](en-Active-Directory) |
| Desktop | KDE Plasma 6 and SDDM with the last user pre-filled | [Structure and modules](en-Structure-and-modules) |
| Applications | Firefox, Microsoft 365, VS Code, WhatsApp, FreeRDP, Pinta, NAPS2, Haruna, OBS Studio, SolidCraft, PrusaSlicer | [References](en-References#applications) |
| Proxmox VE | Web UI at `https://172.30.20.1:8006`, VM network 172.30.20.0/24 with NAT | [Proxmox and VM network](en-Proxmox-and-VM-network) |
| VM Station | multiple Proxmox servers, RDP and SSH consoles in tabs | [VM Station](en-VM-Station) |
| Drivers | firmware, Intel/AMD/NVIDIA graphics, printers, scanners; `driver-check` | [Drivers and firmware](en-Drivers-and-firmware) |
| Management | `sudo nix-tools` menu | [nix-tools](en-nix-tools) |
| Updates | daily notification, `system-update`, `config-update`, `system-clean` | [Updates](en-Updates) |

Known limits: [Notes and limits](en-Notes-and-limits). Technical decisions and
solved problems: `docs/MEMORIA.md` in the repository (Italian).

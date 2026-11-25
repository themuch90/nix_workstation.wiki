# References

[Italiano](Riferimenti)

External components used by the configuration and where they come from.
Unless stated otherwise, packages come from [nixpkgs](https://github.com/NixOS/nixpkgs)
(`nixos-26.05` branch) and are downloaded prebuilt from the official
`cache.nixos.org` cache.

## Platform

| Component | Purpose | Source |
|---|---|---|
| [NixOS](https://nixos.org) 26.05 | operating system | nixpkgs |
| [Proxmox VE](https://www.proxmox.com/proxmox-virtual-environment) | virtualization (KVM/QEMU, Web UI) | [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos) flake, a community project **not supported by Proxmox Server Solutions**; binaries from the project cache `cache.saumon.network` |
| [KDE Plasma 6](https://kde.org/plasma-desktop/) and [SDDM](https://github.com/sddm/sddm) | desktop and login screen | nixpkgs |
| [SSSD](https://sssd.io), [adcli](https://gitlab.freedesktop.org/realmd/adcli), [MIT Kerberos](https://web.mit.edu/kerberos/) | Active Directory integration | nixpkgs |
| [NetworkManager](https://networkmanager.dev) | network and VPN | nixpkgs |
| [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) | DHCP and DNS for the VM network | nixpkgs |
| [fwupd / LVFS](https://fwupd.org) | firmware updates | nixpkgs |
| [Gutenprint](https://gimp-print.sourceforge.io), [HPLIP](https://developers.hp.com/hp-linux-imaging-and-printing), [brlaser](https://github.com/pdewacht/brlaser), [sane-airscan](https://github.com/alexpevzner/sane-airscan) | printers and scanners | nixpkgs |
| [nix-ld](https://github.com/nix-community/nix-ld) | generic binaries for VS Code extensions | nixpkgs |
| [newt (whiptail)](https://pagure.io/newt) | dialogs of `nix-tools` and `new-pc` | nixpkgs |

## Applications

| Application | Module | Source |
|---|---|---|
| [Firefox](https://www.mozilla.org/firefox/) | `my.apps.firefox` | nixpkgs |
| [Microsoft Edge](https://www.microsoft.com/edge) (Microsoft 365) | `my.apps.office365` | nixpkgs, proprietary license |
| [ONLYOFFICE Desktop Editors](https://www.onlyoffice.com/desktop.aspx) | `my.apps.onlyoffice` | nixpkgs |
| [LocalSend](https://localsend.org) | `my.apps.localsend` | nixpkgs |
| [Visual Studio Code](https://code.visualstudio.com) | `my.apps.vscode` | nixpkgs, proprietary license; **rebuilt locally** (see below) |
| [ZapZap](https://github.com/rafatosta/zapzap) (unofficial WhatsApp Web client) | `my.apps.whatsapp` | nixpkgs |
| [FreeRDP](https://www.freerdp.com) | `my.apps.freerdp`, VM Station | nixpkgs |
| [Pinta](https://www.pinta-project.com) | `my.apps.pinta` | nixpkgs |
| [NAPS2](https://www.naps2.com) | `my.apps.naps2` | nixpkgs |
| [Haruna](https://haruna.kde.org) | `my.apps.haruna` | nixpkgs |
| [OBS Studio](https://obsproject.com) | `my.apps.obsstudio` | nixpkgs |
| [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) | `my.apps.prusaslicer` | nixpkgs |
| [Bambu Studio](https://github.com/bambulab/BambuStudio) | `my.apps.bambustudio` (off by default) | nixpkgs, AGPL with a proprietary network plugin; **compiled locally** (see below) |
| [SolidCraft](https://github.com/tangency-labs/solidcraft) | `my.apps.solidcraft` | project flake, stable releases only ([Updates](en-Updates#stable-releases-only)); **compiled locally** (see below) |

## Locally compiled components

These are not available from a binary cache and are compiled on the PC during
`nixos-rebuild`.

| Component | Reason | Impact |
|---|---|---|
| SolidCraft | the project publishes no binary cache | about 30 minutes and 1 GB of Rust dependencies on the first build and on every new SolidCraft release; disable with `my.apps.solidcraft.enable = false;` |
| Bambu Studio | nixpkgs marks it unfree (proprietary network plugin), so it is not in the official cache | long build on the first build and on every update; only if enabled |
| Visual Studio Code | fix to the nixpkgs recipe (tolerant removal of `ripgrep`) | package is repacked, a few minutes |
| VM Station | application of this repository ([pkgs/vmstation](en-VM-Station)), Python with [PySide6](https://doc.qt.io/qtforpython-6/) | a few seconds |
| Management scripts | `new-pc`, `nix-tools`, `app-manager`, `repo-urls`, `config-sync`, `remote-update`, `update-check`, `system-update`, `config-update`, `system-clean`, `driver-check`, `ad-join`, `ad-status`, `ad-leave` | a few seconds (checked with ShellCheck) |
| Microsoft 365 launchers | menu entries with the official icons downloaded from the Microsoft CDN | a few seconds |

## Reference documentation

- [NixOS manual](https://nixos.org/manual/nixos/stable/) and [NixOS options](https://search.nixos.org/options)
- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
- [SSSD Active Directory provider](https://sssd.io/docs/ad/ad-provider.html)
- [xfreerdp options](https://github.com/FreeRDP/FreeRDP/wiki/CommandLineInterface-(3.x))
- [VirtIO drivers for Windows](https://github.com/virtio-win/virtio-win-pkg-scripts)

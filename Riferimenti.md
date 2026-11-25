# Riferimenti

[English](en-References)

Componenti esterni usati dalla configurazione, con la loro provenienza. Salvo
dove indicato, i pacchetti provengono da [nixpkgs](https://github.com/NixOS/nixpkgs)
(ramo `nixos-26.05`) e sono scaricati già compilati dalla cache ufficiale
`cache.nixos.org`.

## Piattaforma

| Componente | Uso | Provenienza |
|---|---|---|
| [NixOS](https://nixos.org) 26.05 | sistema operativo | nixpkgs |
| [Proxmox VE](https://www.proxmox.com/proxmox-virtual-environment) | virtualizzazione (KVM/QEMU, Web UI) | flake [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos), progetto della comunità **non supportato da Proxmox Server Solutions**; binari dalla cache del progetto `cache.saumon.network` |
| [KDE Plasma 6](https://kde.org/plasma-desktop/) e [SDDM](https://github.com/sddm/sddm) | desktop e schermata di accesso | nixpkgs |
| [SSSD](https://sssd.io), [adcli](https://gitlab.freedesktop.org/realmd/adcli), [MIT Kerberos](https://web.mit.edu/kerberos/) | integrazione Active Directory | nixpkgs |
| [NetworkManager](https://networkmanager.dev) | rete e VPN | nixpkgs |
| [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) | DHCP e DNS della rete VM | nixpkgs |
| [fwupd / LVFS](https://fwupd.org) | aggiornamenti firmware | nixpkgs |
| [Gutenprint](https://gimp-print.sourceforge.io), [HPLIP](https://developers.hp.com/hp-linux-imaging-and-printing), [brlaser](https://github.com/pdewacht/brlaser), [sane-airscan](https://github.com/alexpevzner/sane-airscan) | stampanti e scanner | nixpkgs |
| [nix-ld](https://github.com/nix-community/nix-ld) | binari generici per le estensioni di VS Code | nixpkgs |
| [newt (whiptail)](https://pagure.io/newt) | finestre di `nix-tools` e `new-pc` | nixpkgs |

## Applicazioni

| Applicazione | Modulo | Provenienza |
|---|---|---|
| [Firefox](https://www.mozilla.org/firefox/) | `my.apps.firefox` | nixpkgs |
| [Microsoft Edge](https://www.microsoft.com/edge) (Microsoft 365) | `my.apps.office365` | nixpkgs, licenza proprietaria |
| [ONLYOFFICE Desktop Editors](https://www.onlyoffice.com/desktop.aspx) | `my.apps.onlyoffice` | nixpkgs |
| [LocalSend](https://localsend.org) | `my.apps.localsend` | nixpkgs |
| [Visual Studio Code](https://code.visualstudio.com) | `my.apps.vscode` | nixpkgs, licenza proprietaria; **ricostruito localmente** (vedi sotto) |
| [ZapZap](https://github.com/rafatosta/zapzap) (client non ufficiale di WhatsApp Web) | `my.apps.whatsapp` | nixpkgs |
| [FreeRDP](https://www.freerdp.com) | `my.apps.freerdp`, VM Station | nixpkgs |
| [Pinta](https://www.pinta-project.com) | `my.apps.pinta` | nixpkgs |
| [NAPS2](https://www.naps2.com) | `my.apps.naps2` | nixpkgs |
| [Haruna](https://haruna.kde.org) | `my.apps.haruna` | nixpkgs |
| [OBS Studio](https://obsproject.com) | `my.apps.obsstudio` | nixpkgs |
| [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) | `my.apps.prusaslicer` | nixpkgs |
| [Bambu Studio](https://github.com/bambulab/BambuStudio) | `my.apps.bambustudio` (spento di default) | nixpkgs, AGPL con plugin di rete proprietario; **compilato localmente** (vedi sotto) |
| [SolidCraft](https://github.com/tangency-labs/solidcraft) | `my.apps.solidcraft` | flake del progetto, solo release stabili ([Aggiornamenti](Aggiornamenti#solo-release-stabili)); **compilato localmente** (vedi sotto) |

## Componenti compilati localmente

Non sono disponibili in una cache binaria e vengono compilati sul PC durante
`nixos-rebuild`.

| Componente | Motivo | Impatto |
|---|---|---|
| SolidCraft | il progetto non pubblica una cache binaria | circa 30 minuti e 1 GB di dipendenze Rust al primo build e a ogni nuova release di SolidCraft; si disattiva con `my.apps.solidcraft.enable = false;` |
| Bambu Studio | nixpkgs lo classifica non libero (plugin di rete proprietario), quindi non è nella cache ufficiale | compilazione lunga al primo build e a ogni aggiornamento; solo se attivato |
| Visual Studio Code | correzione della ricetta nixpkgs (rimozione di `ripgrep` resa tollerante) | ricompattamento del pacchetto, pochi minuti |
| VM Station | applicazione di questo repository ([pkgs/vmstation](VM-Station)), Python con [PySide6](https://doc.qt.io/qtforpython-6/) | pochi secondi |
| Script di gestione | `new-pc`, `nix-tools`, `app-manager`, `repo-urls`, `config-sync`, `remote-update`, `update-check`, `system-update`, `config-update`, `system-clean`, `driver-check`, `ad-join`, `ad-status`, `ad-leave` | pochi secondi (verificati con ShellCheck) |
| Lanciatori Microsoft 365 | voci di menu con le icone ufficiali scaricate dal CDN Microsoft | pochi secondi |

## Documentazione di riferimento

- [Manuale NixOS](https://nixos.org/manual/nixos/stable/) e [opzioni NixOS](https://search.nixos.org/options)
- [Documentazione Proxmox VE](https://pve.proxmox.com/pve-docs/)
- [Manuale SSSD per Active Directory](https://sssd.io/docs/ad/ad-provider.html)
- [Opzioni di xfreerdp](https://github.com/FreeRDP/FreeRDP/wiki/CommandLineInterface-(3.x))
- [Driver VirtIO per Windows](https://github.com/virtio-win/virtio-win-pkg-scripts)

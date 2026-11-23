# Installazione

[English](en-Installation)

## Prerequisiti

- PC UEFI con virtualizzazione attiva nel BIOS (Intel VT-x / AMD-V).
- Chiavetta USB con la ISO `nixos-graphical-26.05...-x86_64-linux.iso`
  ([download](https://nixos.org/download/))
  (scrivila con Rufus in modalità **DD** oppure con Ventoy/balenaEtcher).
- Connessione Internet durante l'installazione.
- Per AD: nome del dominio, un account con diritti di join, DNS che punti ai DC.
- Sul server git: un repository **privato e vuoto** per il PC, es.
  `nix_workstation_pc01` (non un fork del generico).

## 1. Sistema base

1. Avvia dalla chiavetta e scegli la voce grafica.
2. Lancia l'installer grafico (Calamares) e procedi:
   - lingua Italiano, tastiera `it`, fuso orario Europe/Rome;
   - desktop: **KDE Plasma** (o "nessun desktop": verrà comunque installato);
   - partizionamento: "Cancella disco" (EFI + root ext4) o come preferisci;
   - crea un utente temporaneo qualsiasi (**verrà rimosso**, vedi sotto).
3. Riavvia ed entra con l'utente temporaneo.

<details>
<summary>Alternativa: installazione manuale da terminale</summary>

```bash
sudo -i
# ATTENZIONE: cancella /dev/nvme0n1 (verifica con lsblk!)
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
Poi prosegui dal punto 2 sul sistema installato.
</details>

## 2. Configurazione del PC

Lancia il wizard: crea il repository del PC dal modello `hosts/workstation`,
applica la configurazione e la invia al server. Dettagli in
[Nuovo PC](Nuovo-PC).

Copia l'indirizzo del repository (pulsante *Code* o *Clone* della sua pagina
principale, non quello di questa wiki)
e incollalo quando il comando lo chiede: `install.sh` lo legge dal clone e lo
propone al wizard come repository generico.

```bash
read -rp "Indirizzo del repository: " URL && nix-shell -p git --run "git clone '$URL' ~/nix_workstation" && sudo ~/nix_workstation/install.sh
```

La prima applicazione scarica diversi GB: Proxmox VE arriva già compilato
dalla cache di [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos) (`cache.saumon.network`), mentre SolidCraft
viene compilato sul PC (circa 30 minuti; vedi [Riferimenti](Riferimenti#componenti-compilati-localmente)).
Se `nixos-rebuild` fallisce il sistema resta quello dell'installer: l'errore
completo è in `/root/rebuild.log`. **Riavvia solo se è andato a buon fine.**

> **Utenti:** la configurazione usa `users.mutableUsers = false`: esistono
> solo gli utenti dichiarati. L'utente temporaneo dell'installer **sparisce**.
> Dopo il riavvio entra con l'amministratore locale scelto nel wizard.

## 3. Dopo il riavvio

1. Join al dominio: `sudo ad-join administrator` → [Active Directory](Active-Directory).
2. Driver video: `sudo driver-check` e incolla il blocco proposto in
   `/etc/nixos/hosts/<pc>/default.nix` → [Driver e firmware](Driver-e-firmware).
3. `sudo config-update`: applica e invia la modifica al server.

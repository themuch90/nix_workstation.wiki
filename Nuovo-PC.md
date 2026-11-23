# Nuovo PC (wizard)

[English](en-New-PC)

Si parte **sempre** dal modello generico `hosts/workstation`, mai dalla
cartella di un altro PC: così si hanno i default aggiornati e nessun valore di
un'altra macchina (driver, bus ID, password).

## Prima di iniziare

- NixOS installato ([Installazione](Installazione), punto 1).
- Sul server git un repository **privato e vuoto** (non un fork), es.
  `nix_workstation_pc01`.

## Il wizard `new-pc`

Copia l'indirizzo del repository (pulsante *Code* o *Clone* della sua pagina
principale, non quello di questa wiki)
e incollalo quando il comando lo chiede: `install.sh` lo legge dal clone e lo
propone al wizard come repository generico.

```bash
read -rp "Indirizzo del repository: " URL && nix-shell -p git --run "git clone '$URL' ~/nix_workstation" && sudo ~/nix_workstation/install.sh
```

È un menu a finestre come [nix-tools](nix-tools) (frecce, Tab, Invio; *Annulla*
chiede se uscire). Le finestre sono in inglese. Funziona in due fasi:

**1. Domande** (nessuna modifica al sistema):

| Domanda | Note |
|---|---|
| *PC name* | nome del PC, max 15 caratteri; è anche il nome nel dominio e il profilo `/etc/nixos#<nome>` |
| *URL of this PC's repository* | il login git viene chiesto qui, una volta sola |
| *URL of the generic repository* | proposto da solo: l'indirizzo da cui hai clonato (`install.sh`) o lo stesso server del repository del PC, senza `_<nome>` |
| *Name of the local administrator*, password | salvata solo come hash SHA-512 |
| *Use the same password for root too?* | serve per `root@pam` nella Web UI di Proxmox |
| *Active Directory domain* | vuoto = PC senza dominio (AD spento) |
| *AD users as administrators* | oltre al gruppo `domain admins` |
| *What to install on this PC* | elenco con le caselle: applicazioni, Proxmox VE (con la rete VM), VM Station; spuntate come nel modello, ONLYOFFICE e Bambu Studio no; si cambiano anche dopo con `sudo app-manager` |
| *Save the git login…?* | in `/root/.git-credentials`, per `update-check` e `config-update` |

**2. Riepilogo** con tutte le risposte e la domanda *Run now?*

**3. Esecuzione**, con ogni comando mostrato a schermo:

1. controlla che il repository del PC sia vuoto (altrimenti si ferma);
2. clona il repository e copia `hosts/workstation` in `hosts/<nome>` con i
   valori inseriti e lo `system.stateVersion` dell'installazione;
3. prende `hardware-configuration.nix` generato dall'installer;
4. scrive `flake.nix` con l'input `base` e i pacchetti (nixpkgs, Proxmox,
   SolidCraft) bloccati nel repository del PC ([Repository del PC](Repository-del-PC));
5. sposta `/etc/nixos` in `/etc/nixos.orig` e mette al suo posto il nuovo repository;
6. crea `flake.lock` e applica con `nixos-rebuild switch` (log in `/root/rebuild.log`);
7. **solo se l'applicazione riesce**: commit e invio al server.

Alla fine mostra i passi successivi: riavvio, `ad-join`, `driver-check`,
`config-update`.

Per provarlo senza toccare il sistema:

```bash
new-pc --target /tmp/prova --no-switch
```

## Ripristino (PC reinstallato)

Se all'URL del repository del PC c'è già una configurazione riconoscibile
(`flake.nix` con `base.lib.mkHost` e `hosts/<nome>/default.nix`), il wizard
mostra di quale PC è e l'ultimo commit, e chiede se **ripristinarla**:

1. *Use the hardware-configuration.nix of this installation?* — **Sì** se il
   disco è stato formattato o è un altro PC (gli identificativi dei dischi
   cambiano e quello salvato non farebbe avviare il sistema); in quel caso
   viene salvato con un commit;
2. con l'hardware della nuova installazione confronta anche i **driver
   grafici** salvati (`my.hardware.drivers`) con la scheda video del PC, con
   lo stesso rilevamento di `driver-check`. Se sono diversi (un altro PC,
   un'altra GPU, altri indirizzi PCI per PRIME) mostra i due blocchi e chiede
   se sostituirli: **Sì** consigliato, driver sbagliati possono lasciare lo
   schermo nero. Le altre impostazioni del blocco (Bluetooth, stampanti,
   scanner) restano; la sostituzione viene salvata con un commit;
3. login salvato (come sopra), riepilogo, *Run now?*;
4. mette il repository in `/etc/nixos` (la cartella dell'installer va in
   `/etc/nixos.orig`), applica e, se ha fatto un commit, lo invia.

Nome, utenti, password, dominio e applicazioni restano quelli salvati.
Dopo il riavvio: `sudo ad-join administrator` (il PC va riunito al dominio
dopo una reinstallazione), `sudo driver-check` (Bluetooth, firmware) e
`sudo config-update`. Il PC deve avviarsi in UEFI (systemd-boot) e, avendo lo
stesso nome, il vecchio PC non deve restare acceso nel dominio.

Se il repository non è vuoto ma non contiene una configurazione riconoscibile,
o se rispondi *No*, il wizard esce senza modificare nulla.

## A mano (stessi passi del wizard)

```bash
sudo -i

# flake e cache Proxmox non sono ancora attivi: abilitali per questa shell
export NIX_CONFIG='experimental-features = nix-command flakes
extra-substituters = https://cache.saumon.network/proxmox-nixos
extra-trusted-public-keys = proxmox-nixos:D9RYSWpQQC/msZUWphOY2I5RLH5Dd6yQcaHIuug7dWM='

nix-shell -p git

mv /etc/nixos /etc/nixos.orig
git clone https://git.example.com/it/nix_workstation_pc01.git /etc/nixos
git clone https://git.example.com/it/nix_workstation.git /root/nix_workstation

mkdir -p /etc/nixos/hosts/pc01
cp /root/nix_workstation/hosts/workstation/default.nix /etc/nixos/hosts/pc01/
cp /etc/nixos.orig/hardware-configuration.nix /etc/nixos/hosts/pc01/
cp /root/nix_workstation/.gitignore /etc/nixos/
cat > /etc/nixos/flake.nix <<'EOF'
{
  description = "Configurazione del PC pc01 (basata su nix_workstation)";

  # configurazione generica: ramo main del repository comune
  inputs.base.url = "git+https://git.example.com/it/nix_workstation.git";

  outputs = { base, ... }: {
    # nixos-rebuild switch --flake /etc/nixos#pc01
    nixosConfigurations.pc01 = base.lib.mkHost { name = "pc01"; path = ./hosts/pc01; };
  };
}
EOF

# hostName = "pc01", dominio AD, utente amministratore, password
nano /etc/nixos/hosts/pc01/default.nix

cd /etc/nixos
git add -A
nixos-rebuild switch --flake /etc/nixos#pc01 2>&1 | tee /root/rebuild.log
# riavvia SOLO se l'ultima riga non contiene "error"
git -c user.name=locale -c user.email=locale@localhost commit -m "pc01: configurazione iniziale"
git push -u origin HEAD:main
reboot
```

# Modifiche frequenti

[English](en-Common-changes)

Gli esempi usano il PC `pc01`: sostituisci con il nome del tuo PC (è la
cartella in `/etc/nixos/hosts/`).

## Applicare una modifica

```bash
sudo nano /etc/nixos/hosts/pc01/default.nix
sudo config-update                 # applica e invia al server
```

Oppure da `sudo nix-tools` → *Edit this PC's configuration*.

**Provare prima di applicare** (torna indietro al riavvio):

```bash
cd /etc/nixos && sudo git add -A
sudo nixos-rebuild test --flake /etc/nixos#pc01
```

## Cambiare la password dell'amministratore locale

```bash
nix-shell -p mkpasswd --run 'mkpasswd -m sha-512'
```

Incolla l'hash in `my.users.localAdmin.hashedPassword` e applica.
(`passwd` non ha effetto permanente: gli utenti sono dichiarativi.)

## Password di root (Web UI Proxmox come root@pam)

Stesso comando, hash in `my.users.localAdmin.rootHashedPassword`.

## Rinominare il PC

Cambia `my.core.hostName` (max 15 caratteri: lettere, numeri, trattino),
applica e rifai `sudo ad-join administrator`. Il profilo del flake
(`/etc/nixos#pc01`) e la cartella `hosts/pc01` restano invariati.

## Attivare o disattivare le applicazioni

```bash
sudo app-manager                          # elenco con le caselle
sudo app-manager list                     # stato di ogni applicazione
sudo app-manager enable bambustudio       # attiva (anche più di una)
sudo app-manager disable whatsapp         # disattiva
```

È anche in `sudo nix-tools` → *Enable or disable applications*. Elenca tutte le
applicazioni dei moduli `my.apps.*` e VM Station, comprese quelle spente
all'installazione (es. ONLYOFFICE, Bambu Studio). Per ogni modifica:

1. cambia le righe `enable` in `hosts/<pc>/default.nix` (attive, spente,
   commentate o assenti);
2. controlla con Nix che il risultato sia quello voluto;
3. applica con `nixos-rebuild switch`;
4. solo se riesce, fa il commit e lo invia al server (come `config-update`);
   se qualcosa va storto il file torna com'era.

SolidCraft e Bambu Studio vengono compilati sul PC: la prima applicazione
richiede molto tempo ([Riferimenti](Riferimenti#componenti-compilati-localmente)).

Le funzioni che non sono applicazioni si spengono a mano nel file del PC:

```nix
my.virtualization.proxmox.enable = false;
```

## Driver

`sudo driver-check` e incolla il blocco proposto → [Driver e firmware](Driver-e-firmware).

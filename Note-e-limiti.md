# Note e limiti

[English](en-Notes-and-limits)

## Stato del progetto

La configurazione è sperimentale e **non è consigliata per l'uso in
produzione**:

- Proxmox VE non è installato nella forma ufficiale (Debian), ma tramite
  [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos), progetto della
  comunità in sviluppo e non supportato da Proxmox Server Solutions. Per
  ambienti di produzione è indicata l'installazione ufficiale di
  [Proxmox VE](https://www.proxmox.com/proxmox-virtual-environment) con una
  sottoscrizione.
- proxmox-nixos supporta solo la propria versione di nixpkgs: non aggiungere
  `inputs.nixpkgs.follows` a `proxmox-nixos`.
- Alcuni componenti sono compilati localmente o modificati rispetto a nixpkgs:
  vedi [Riferimenti](Riferimenti#componenti-compilati-localmente).

## Sicurezza

- Il modello generico contiene la password pubblica `CHANGEME`. Il wizard la
  sostituisce con un hash SHA-512; gli hash sono attaccabili offline, quindi
  usare password robuste e mantenere **privato** il repository del PC.
- Il login SSH di root con password è disabilitato.

## Funzionamento

- **Login offline:** disponibile solo per gli utenti che hanno già effettuato
  almeno un accesso in rete su quel PC.
- **Orologio:** Kerberos tollera al massimo 5 minuti di differenza con il
  controller di dominio; se il join non riesce verificare `timedatectl`.
- **Console incorporata:** xfreerdp è un client X11 e VM Station usa X11
  (XWayland anche nella sessione Plasma Wayland). Se l'incorporamento non
  funziona con una VM, disattivare *Mostra la console dentro VM Station*: la
  console si apre in una finestra separata.
- **SolidCraft** non ha una cache binaria: il primo build richiede circa 30
  minuti e 1 GB di dipendenze.
- **Aggiornamenti di nixpkgs:** se il nome di un pacchetto o di un'opzione
  cambia, `nixos-rebuild` indica file e riga del modulo da correggere.

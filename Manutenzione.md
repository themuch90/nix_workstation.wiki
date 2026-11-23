# Manutenzione

[English](en-Maintenance)

Tre tipi di modifica, ognuno nel suo posto.

## 1. Modifiche per tutti i PC → repository generico

Moduli, nuove applicazioni, correzioni e nuove opzioni si sviluppano nel
repository `nix_workstation`.

1. Modifica i moduli in `modules/` (vedi [Struttura e moduli](Struttura-e-moduli)).
2. **Prova su un PC senza commit**, puntando `base` alla copia locale:

   ```bash
   sudo nixos-rebuild test --flake /etc/nixos#pc01 --override-input base /home/utente/nix_workstation
   ```

   `test` non è permanente: al riavvio torna la versione precedente.
3. Commit e push del generico.
4. Su ogni PC `update-check` avvisa; `sudo config-update` installa.

Regole:

- **mai valori di una macchina** nel generico (hostname, dominio, utenti,
  bus ID, password): solo default ed esempi commentati;
- un'opzione nuova deve avere un **default sensato**, così i PC esistenti
  funzionano senza modifiche;
- se aggiungi un'opzione al modello `hosts/workstation/default.nix` e il
  wizard deve compilarla, aggiorna `pkgs/new-pc/new-pc.sh`: il wizard si
  ferma con un messaggio se non trova nel modello il testo che si aspetta.

## 2. Modifiche di un solo PC → repository del PC

Nome, utenti, password, dominio, driver, applicazioni accese o spente:
`hosts/<pc>/default.nix` nel repository del PC.

- **Sul PC:** `sudo nix-tools` → *Edit this PC's configuration*,
  oppure `sudo nano /etc/nixos/hosts/<pc>/default.nix`; poi
  `sudo config-update` (applica e invia al server).
- **Da un altro PC:** clona `nix_workstation_<pc>`, modifica, push; poi sul
  PC `sudo config-update`.

## 3. Pacchetti → `system-update`

nixpkgs, Proxmox, SolidCraft: `sudo system-update` su ogni PC quando
`update-check` lo segnala (vedi [Aggiornamenti](Aggiornamenti)).

## Tornare indietro

| Cosa | Come |
|---|---|
| ultima applicazione | `sudo nix-tools` → *Rollback*, oppure versione precedente nel menu di avvio |
| una versione del generico | nel repository del PC: `git revert` del commit `flake.lock: configurazione generica …`, poi `sudo nixos-rebuild switch --flake /etc/nixos#<pc>` |
| una modifica del PC | `git revert` del commit nel repository del PC, poi `sudo config-update` |

## Un nuovo PC

[Nuovo PC (wizard)](Nuovo-PC).

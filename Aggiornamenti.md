# Aggiornamenti

[English](en-Updates)

Due tipi di aggiornamento, indipendenti. Nessuno parte da solo: il sistema
avvisa, tu decidi quando installare.

| Comando | Cosa aggiorna |
|---|---|
| `sudo system-update` | i **pacchetti**: tutti gli input del flake (nixpkgs, Proxmox, SolidCraft e, nel repository del PC, anche `base`) |
| `sudo config-update` | la **configurazione**: scarica il repository del PC e porta `base` all'ultima versione del generico |

## Controllo giornaliero: `update-check`

Ogni giorno alle 10:00 (o all'accensione, se il PC era spento) confronta ogni
input del flake con l'ultima versione online e invia una **notifica desktop**
con le novità e il link al confronto. Non installa nulla.

La notifica **resta sullo schermo finché non la chiudi** e, finché gli
aggiornamenti non sono installati, **ricompare a ogni accesso** (anche se al
momento del controllo nessuno era collegato). `sudo system-update` la
azzera. Per una notifica normale che sparisce da sola:
`my.maintenance.updateCheck.persistentNotification = false;`.

```bash
update-check                          # controllo manuale
cat /var/lib/update-check/report.txt  # ultimo esito
journalctl -u update-check            # log
```

Nel repository del PC controlla anche `base`; per `base` serve `gitCredentialsFile`
([Repository del PC](Repository-del-PC#login)).
Orario e destinatari: `my.maintenance.updateCheck.time` / `.notifyUsers`.

## Pacchetti: `system-update`

```bash
sudo system-update
```

Salva una copia di `flake.lock` (`flake.lock.bak-<data>`), porta gli input
bloccati su una release all'ultima release stabile (vedi sotto), aggiorna
tutti gli input, applica e (repository del PC) fa il commit di `flake.nix` e
`flake.lock` e li invia. Poi tiene la versione in uso e le **2 precedenti**,
elimina le altre e libera lo spazio (`my.maintenance.updateCheck.keepPrevious`,
minimo 2).
Se qualcosa non va: al riavvio scegli la versione precedente nel menu di
avvio, oppure `sudo nix-tools` → *Rollback*.

### Solo release stabili

SolidCraft è bloccato su un tag di release (`github:tangency-labs/solidcraft/v0.44.1`)
e non sul ramo principale: le prerelease (release candidate `-rc`, build
`-nightly`) non vengono mai installate.

- `update-check` confronta il tag con l'ultima release stabile pubblicata su
  GitHub (*latest release*, che esclude prerelease e bozze) e la segnala come
  `• solidcraft: v0.44.1 → v0.45.0 (stable release)`;
- `system-update` sostituisce il tag in `flake.nix` con quello nuovo e lo installa.

Vale per ogni input `github:` del `flake.nix` del PC il cui riferimento è un
numero di versione (`v1.2.3` o `1.2.3`); i tag con un suffisso non sono mai
considerati release. Proxmox (proxmox-nixos) non pubblica release e segue il
proprio ramo principale; nixpkgs segue il ramo stabile `nixos-26.05`.

## Configurazione: `config-update`

```bash
sudo config-update                # salva, scarica, aggiorna base, applica, invia
sudo config-update --no-switch    # solo scarica e aggiorna, senza applicare
```

1. salva le modifiche fatte sul PC in un commit (`configurazione locale …`);
2. scarica il repository del PC e rimette sopra le modifiche locali;
3. porta `base` all'ultima versione del generico (commit `flake.lock: configurazione generica …`);
   i pacchetti (nixpkgs, Proxmox, SolidCraft) restano quelli installati;
4. applica con `nixos-rebuild switch`;
5. solo se riesce, invia i commit al server.

Dopo ogni applicazione riuscita, `config-update`, `system-update`, `app-manager` e
`config-sync` riavviano la barra di Plasma degli utenti collegati (la barra
lampeggia un attimo, le finestre restano aperte): il riavvio dei servizi di
sistema può bloccare la barra al 100% di CPU (widget Alimentazione e batteria).
A mano: `systemctl --user restart plasma-plasmashell`.

## Allineamento automatico e da remoto: `config-sync`

Per gestire i PC dal server: modifichi la configurazione di un PC sul git
(es. `onlyoffice.enable = true;` in `hosts/<pc>/default.nix` del suo
repository) e il PC si allinea da solo, senza passare dal PC.

```nix
# hosts/<pc>/default.nix del PC
my.maintenance.updateCheck.gitCredentialsFile = "/root/.git-credentials";
my.maintenance.configSync = {
  enable = true;
  interval = "15min";    # ogni quanto controlla il repository del PC
};
```

- ogni 15 minuti controlla se nel repository del PC ci sono commit nuovi; se
  sì lancia `config-update` (che aggiorna anche `base`), poi tiene la versione
  in uso e le 2 precedenti, elimina le altre, libera lo spazio e avvisa gli
  utenti collegati con una notifica;
- gira come root: l'utente del PC non deve essere amministratore;
- se fallisce (errore nella configurazione, conflitto con modifiche locali,
  rete) il sistema resta com'era, l'eventuale conflitto viene annullato e lo
  stesso commit non viene riprovato: riprova al commit successivo;
- serve un login salvato: `/root/.git-credentials` con un **token per PC**
  (lettura e scrittura sul repository del PC, lettura sul generico), es.
  `https://utente:TOKEN@git.example.com`; il Vault di KDE non è disponibile
  senza sessione.

Per non aspettare il timer, dal tuo PC:

```bash
remote-update pc01 pc02          # ssh + sudo config-sync --force su ogni PC
remote-update -u admin pc01      # con un altro utente amministratore
```

Chiede la password sudo di ogni PC (o usa la chiave SSH) e alla fine elenca i
PC allineati e quelli falliti. `sudo config-sync` funziona anche con il timer
spento; il log del timer: `journalctl -u config-sync`.

## Login al repository

Se il server git richiede il login, gli script lo cercano in quest'ordine,
senza mai salvarlo in chiaro nel repository:

1. file di sistema `my.maintenance.updateCheck.gitCredentialsFile`
   (es. `/root/.git-credentials`, permessi 600);
2. **portafoglio KDE** (KWallet) dell'utente che ha lanciato `sudo`;
3. file `git-credentials` in una **Cassaforte KDE** aperta;
4. richiesta nel terminale. Se il download riesce chiede:

   ```
   >> Save user and password for git.example.com in the KDE Wallet? [Y/n]
   ```

Credenziali del portafoglio rifiutate (password cambiata): le richiede e
propone di nuovo il salvataggio. Si vedono e si cancellano con
*KWalletManager* (voce "Configurazione NixOS: git …").

**Con la Cassaforte KDE** (Plasma Vault): crea una Cassaforte (icona
*Cassaforti* nel pannello), aprila e crea dentro il file `git-credentials`:

```
https://utente:TOKEN@git.example.com
```

Si consiglia un token di accesso personale al posto della password. Lo script lo legge come
l'utente di `sudo` solo con la Cassaforte aperta. Nome del file:
`my.maintenance.updateCheck.vaultCredentialsFile` (vuoto = disattivato).

## Se compare un conflitto

Succede solo se sul PC e sul server sono cambiate **le stesse righe** dello
stesso file. Il comando si ferma e mostra i file coinvolti:

```bash
cd /etc/nixos
sudo nano hosts/pc01/default.nix
```

Cerca i blocchi `<<<<<<<`, `=======`, `>>>>>>>`, tieni la parte giusta,
cancella le righe dei segni, poi:

```bash
sudo git add hosts/pc01/default.nix
sudo GIT_EDITOR=true git -c user.name=locale -c user.email=locale@localhost rebase --continue
sudo config-update
```

Per tornare a com'era prima: `sudo git rebase --abort`.

## Eliminare le versioni precedenti: `system-clean`

Ogni applicazione crea una nuova versione (generazione) che resta su disco e
nel menu di avvio.

```bash
sudo system-clean          # mostra le versioni, chiede quante tenerne e conferma
sudo system-clean 3        # tiene le ultime 3 (chiede conferma)
sudo system-clean 3 -y     # tiene le ultime 3 senza chiedere
```

La versione in uso non viene mai eliminata. Dopo la pulizia libera lo spazio
(`nix-store --gc`) e aggiorna il menu di avvio. Default proposto:
`my.maintenance.updateCheck.keepGenerations` (5). `system-update` e
`config-sync` puliscono già da soli (tengono la versione in uso e 2
precedenti). Resta attiva anche la
pulizia settimanale (`nix.gc`), che elimina le versioni più vecchie di 14 giorni.

## Consigli

- Lavora su `/etc/nixos` **come root** (`sudo -i`): evita *dubious ownership*.
- Cambia solo i **valori** nei blocchi `my.*`; le personalizzazioni grandi
  mettile in un file nuovo, es. `hosts/pc01/local.nix`, importato da `default.nix`.

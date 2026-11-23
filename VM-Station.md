# VM Station

[English](en-VM-Station)

Interfaccia in stile VMware Workstation Pro, in **italiano, inglese, spagnolo
o francese** (segue la lingua del sistema; si cambia in *File → Preferenze →
Lingua*, al riavvio del programma). Si avvia dal menu applicazioni
(**VM Station**) o con `vmstation`.

```
┌ File  VM  Visualizza  Aiuto ───────────────────────────────────────────┐
│ ▶ Accendi ■ Arresta ⏸ Sospendi ⟳ Riavvia │ 🖥 Console ✕ Disconnetti ⛶ │
├──────────────┬─────────────────────────────────────────────────────────┤
│ Libreria     │ [Home] [win11 ×] [ubuntu ×]                             │
│ 🔍 Cerca...  │                                                         │
│ ▾ Proxmox VE │        console RDP della VM incorporata nella scheda    │
│   ▶ win11    │        (xfreerdp, risoluzione adattata alla finestra)   │
│   ■ ubuntu   │                                                         │
│ ▾ Connessioni│                                                         │
│   🖥 server01 │                                                         │
└──────────────┴─────────────────────────────────────────────────────────┘
```

Funzioni:

- **Più server Proxmox**: si aggiungono, modificano e rimuovono dalla scheda
  **Home** (nome, URL, utente, token). Nella Libreria ogni server ha le sue VM
  e container, con lo stato aggiornato ogni 5 s.
- **Clic su un server** → riepilogo come in Proxmox, per ogni nodo: stato,
  versione, CPU, carico, memoria, swap, disco di sistema, uptime, VM accese,
  storage con barre di utilizzo.
- **Clic su una VM** → riepilogo della macchina: stato, CPU, memoria, disco,
  sistema operativo, rete, uptime, note. È una scheda *anteprima*: selezionando
  un'altra VM viene sostituita. Doppio clic o apertura della console la tengono.
- Accendi / Arresta / Spegni / Riavvia / Sospendi / Riprendi (toolbar, menu e tasto destro).
- **Apri console** (`Ctrl+Invio`): IP preso dal guest agent (preferisce la rete VM, 172.30.20.x)
  oppure quello impostato a mano; la console viene incorporata nella scheda.
- Schermo intero `Ctrl+Alt+Invio` (la toolbar resta visibile per uscire).
- Connessioni manuali RDP o SSH verso qualsiasi host (`Ctrl+N`).
- **Impostazioni connessione** per ogni VM o connessione: tipo (RDP o SSH),
  host, porta, **utente e password propri**, dominio (RDP), accesso SSH con
  password o **chiave**, argomenti extra, console in scheda o in finestra separata.

**Password per connessione.** Ogni connessione ha il suo utente e la sua
password. La password si salva nel **portafoglio KDE** (KWallet), mai nel file
di configurazione: si imposta in *Impostazioni connessione* oppure alla prima
connessione con **Ricorda utente e password**. Se la connessione RDP fallisce
(password cambiata) viene richiesta di nuovo; *Dimentica la password salvata*
la cancella. Senza portafoglio la password resta in memoria fino alla chiusura.

**Terminale SSH** (per le macchine senza desktop; i container LXC sono già
impostati su SSH): terminale nella scheda con caratteri leggibili, tema scuro,
10.000 righe di storico, `Ctrl+Maiusc+C` / `Ctrl+Maiusc+V` per copia/incolla.
Togliendo *Terminale dentro VM Station* si apre invece **Konsole** in una
finestra (schede, profili, ricerca). Con la password salvata il login è
automatico (`sshpass`); senza, si usano le chiavi in `~/.ssh` / ssh-agent o la
password viene chiesta nel terminale. Carattere e dimensione: *Preferenze →
Terminale SSH*.

**Accesso SSH con chiave.** In *Impostazioni connessione* scegli
*Accesso: Chiave SSH*: la password non viene più chiesta né usata.

1. *Chiave SSH*: vuoto = chiavi standard di `~/.ssh` e ssh-agent, oppure
   *Sfoglia...* per un file, oppure *Genera chiave...* (ed25519 in
   `~/.ssh/id_ed25519`, passphrase facoltativa).
2. **Copia chiave SSH sulla macchina** (menu *VM*, tasto destro o pulsante
   *Copia chiave SSH* nella scheda): esegue `ssh-copy-id` nel terminale usando
   la password una sola volta. Se riesce, la connessione passa da sola
   all'accesso con chiave.

Se la chiave ha una passphrase, `ssh` la chiede nel terminale (o la prende
dall'ssh-agent).

## Opzioni RDP (FreeRDP)

La console RDP è `xfreerdp` ([FreeRDP](https://www.freerdp.com) 3). Le opzioni principali sono **caselle
da spuntare** in *Impostazioni connessione → Opzioni RDP* (passa il mouse su una
casella per vedere l'opzione xfreerdp corrispondente):

| Casella | Default | Opzione |
|---|---|---|
| Adatta la risoluzione alla finestra | ✅ | `/dynamic-resolution` |
| Appunti condivisi (copia/incolla) | ✅ | `+clipboard` |
| Cartella home del PC dentro la VM | ✅ | `+home-drive` |
| Audio della VM sul PC | ✅ | `/sound` |
| Riconnessione automatica | ✅ | `+auto-reconnect` |
| Accetta il certificato della VM senza chiedere | ✅ | `/cert:ignore` |
| Microfono del PC | | `/microphone` |
| Stampanti del PC | | `/printer` |
| Smart card / firma digitale | | `/smartcard` |
| Grafica fluida (H.264) | | `/gfx` |
| Scala l'immagine invece di cambiare risoluzione | | `/smart-sizing` (esclude la prima) |
| Tutti i monitor (solo con console in finestra) | | `+multimon` |
| Dimensione testo e icone in Windows (100–200%) | 100% | `/scale-desktop:N` |

**Tastiera:** la console RDP usa sempre il layout di tastiera del sistema
(`my.core.keyboardLayout`, es. italiano → `/kbd:layout:0x00000410`), così i
tasti corrispondono anche se Windows è impostato diversamente. Si può forzare un
altro layout o disattivarlo in *File → Preferenze → Tastiera nella VM*.

**Prima connessione:** la prima volta che apri la console di una VM Proxmox si
apre *Impostazioni connessione* (tipo, utente, password, opzioni), poi parte la
connessione.

I default delle caselle si cambiano in *File → Preferenze → Opzioni RDP
predefinite*. Valgono per tutte le connessioni, tranne le caselle cambiate a
mano in una connessione.

Per tutto il resto c'è il campo **Argomenti extra** (avanzato), nella
connessione o nelle Preferenze per tutte. Separa le opzioni con uno spazio; le
opzioni doppie vengono tolte in automatico. Sintassi: `/opzione:valore`,
`+opzione` per attivare, `-opzione` per disattivare. Elenco completo:
`xfreerdp /?` o la [documentazione di FreeRDP](https://github.com/FreeRDP/FreeRDP/wiki/CommandLineInterface-(3.x)). Le tabelle qui sotto descrivono le opzioni più utili, comprese
quelle già presenti come caselle.

VM Station imposta già da sola server e porta (`/v:`), utente (`/u:`), password
(`/p:`), dominio (`/d:`), titolo (`/t:`), dimensione (`/size:`) e incorporamento
nella scheda (`/parent-window:`): **non aggiungerle** negli argomenti.

**Schermo**

| Opzione | Effetto |
|---|---|
| `/dynamic-resolution` | la VM cambia risoluzione seguendo la scheda o la finestra (default) |
| `/smart-sizing` | la VM tiene la sua risoluzione e l'immagine viene scalata per stare nella finestra (testo meno nitido); in alternativa a `/dynamic-resolution` |
| `/scale-desktop:150` | ingrandisce testo e icone di Windows (100–500%), utile su schermi ad alta risoluzione |
| `/scale:140` | fattore di scala dello schermo remoto (100, 140, 180) |
| `/bpp:32` | profondità di colore (16, 24, 32) |
| `+multimon` | usa tutti i monitor (solo con la console in finestra separata) |
| `/monitors:0,1` | sceglie quali monitor usare con `+multimon` |
| `+span` | un unico desktop esteso su più monitor |

Schermo intero: in VM Station usa `Ctrl+Alt+Invio`. L'opzione `/f` va bene solo
con la console in finestra separata.

**Risorse del PC dentro la VM**

| Opzione | Effetto |
|---|---|
| `+clipboard` | copia/incolla tra PC e VM (default) |
| `+home-drive` | la tua home appare in *Questo PC* della VM |
| `/drive:dati,/home/utente/Documenti` | condivide una cartella con il nome indicato (`nome,percorso`); si può ripetere |
| `/sound` | audio della VM sulle casse del PC (default) |
| `/microphone` | microfono del PC nella VM (Teams, chiamate) |
| `/printer` | stampanti del PC disponibili nella VM; `/printer:NomeStampante` per una sola |
| `/smartcard` | lettore di smart card / firma digitale |
| `/usb:id:1234:5678` | passa un dispositivo USB (vendor:product da `lsusb`); richiede i permessi sul dispositivo |

**Prestazioni e rete**

| Opzione | Effetto |
|---|---|
| `/network:lan` | qualità massima su rete veloce (`auto`, `lan`, `broadband`, `modem`...) |
| `/gfx` | grafica moderna (H.264/AVC), più fluida con video e animazioni |
| `+auto-reconnect` | si riconnette da solo se la rete cade |
| `/timeout:30000` | attesa più lunga su collegamenti lenti (millisecondi) |
| `-compression` | disattiva la compressione (solo su rete locale molto veloce) |

**Sicurezza e sessione**

| Opzione | Effetto |
|---|---|
| `/cert:ignore` | accetta il certificato della VM senza chiedere (default; va bene sulla rete VM interna) |
| `/cert:tofu` | accetta il certificato la prima volta e avvisa se cambia |
| `+admin` | sessione console/amministrativa di Windows Server |
| `/gateway:g:gw.example.com,u:utente,d:DOMINIO` | connessione tramite Remote Desktop Gateway |
| `/kbd:layout:0x410` | forza il layout di tastiera italiano nella VM |
| `/log-level:DEBUG` | log dettagliato per capire un errore (visibile sotto la scheda) |

Esempi per *Argomenti extra*, per le opzioni non disponibili come casella:

- una cartella condivisa con un nome: `/drive:progetti,/home/utente/Progetti`
- una sola stampante: `/printer:NomeStampante`
- tramite Remote Desktop Gateway: `/gateway:g:gw.example.com,u:utente,d:DOMINIO`

Errore *"Unexpected keyword"* sotto la scheda: c'è un argomento che xfreerdp non
riconosce, per esempio un percorso senza `/drive:` davanti oppure un errore di
battitura. Il numero dopo *index* indica la posizione dell'argomento sbagliato.

Configurazione: `~/.config/vmstation/config.json` (permessi 600), dove si salva
solo ciò che si cambia. I default (indirizzo di Proxmox, rete VM preferita)
vengono da `/etc/vmstation/config.json`, generato da
`modules/vmstation/default.nix`, e seguono la configurazione NixOS.

Per non digitare la password Proxmox a ogni avvio crea un token API sul server:

```bash
sudo pveum user token add localadmin@pam vmstation --privsep 0
```

e inseriscilo nel server in *Home → Modifica* (Token ID `vmstation` + secret).
`--privsep 0` è importante: con la *Separazione privilegi* attiva il token non ha
permessi e l'elenco delle VM resta vuoto. Su un token già creato:
`sudo pveum user token modify <utente>@pam <token> --privsep 0`.

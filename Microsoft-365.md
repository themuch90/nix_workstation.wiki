# Microsoft 365

[English](en-Microsoft-365)

Microsoft 365 non è disponibile come applicazione nativa per Linux: il modulo
`modules/apps/office365.nix` installa [Microsoft Edge](https://www.microsoft.com/edge) e mette Microsoft 365
nel menu KDE, ogni app con finestra e icona proprie:

- **Word, Excel, PowerPoint, OneDrive, OneNote**: voci di menu con l'icona
  ufficiale che aprono Edge in modalità app. Microsoft non offre per questi
  servizi una web app installabile (Edge creerebbe solo un segnaposto senza
  icona).
- **Outlook, Teams**: web app installate da Edge tramite policy, con
  notifiche. Compaiono al primo avvio di Edge di ogni utente.

1. Apri **Microsoft Edge** una prima volta e accedi con l'account Microsoft 365
   aziendale: il login vale per tutte le app.
2. Se Outlook o Teams non compaiono, verifica su `edge://policy` che
   `WebAppInstallForceList` sia "OK".

Scelta delle app in `hosts/<pc>/default.nix`:

```nix
my.apps.office365.apps = [ "word" "excel" "outlook" "teams" ];  # anche "onenote"
```

Limiti: serve Internet; niente macro VBA o componenti aggiuntivi COM.
Per l'Office desktop completo si può usare una VM Windows con
[WinApps](https://github.com/winapps-org/winapps) (RemoteApp via xfreerdp).

ONLYOFFICE è ancora disponibile (`modules/apps/onlyoffice.nix`), ma è commentato
nella configurazione dell'host: togli il `#` da `onlyoffice.enable = true;` per
riattivarlo, ad esempio per aprire documenti senza connessione.

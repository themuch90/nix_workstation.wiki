# Menu di gestione: `sudo nix-tools`

[English](en-nix-tools)

Un menu testuale (in inglese, compresi i pulsanti e `nmtui`, anche con il sistema in italiano) raccoglie tutti i comandi di gestione (frecce +
Invio, Esc per uscire):

| Sezione | Voci |
|---|---|
| UPDATES (aggiornamenti) | `config-update`, `update-check`, `system-update`, applica la configurazione locale, prova senza renderla permanente |
| VERSIONS (versioni) | **rollback alla versione precedente**, scelta di una versione qualsiasi dall'elenco, `system-clean` |
| DIAGNOSTICS (diagnostica) | servizi in errore e log dell'avvio, `driver-check`, log in tempo reale |
| AD DOMAIN (dominio AD) | `ad-status`, controllo gruppi/sudo di un utente, riavvio SSSD/nscd, svuota cache SSSD, `ad-join` |
| SYSTEM (sistema) | rete e Wi-Fi (`nmtui`), attivazione e disattivazione delle applicazioni ([app-manager](Modifiche-frequenti#attivare-o-disattivare-le-applicazioni)), modifica della configurazione del PC, stato del repository, URL dei repository ([repo-urls](Repository-del-PC#cambiare-gli-url-dei-repository)), riavvio della schermata di login, riavvio/spegnimento |

Il **rollback** (e la scelta di una versione) attiva subito la versione scelta
e la rende quella predefinita anche ai prossimi avvii. I file in `/etc/nixos`
non cambiano: al prossimo aggiornamento la configurazione attuale viene
riapplicata. Se il PC non si avvia affatto, la versione precedente si sceglie
dal menu di avvio (systemd-boot).

*Edit this PC's configuration* apre `/etc/nixos/hosts/<pc>/default.nix`
e propone di applicare subito.

Funziona anche dalla console di testo (**Ctrl+Alt+F3**) quando la grafica non
parte. Si spegne con `my.maintenance.nixTools.enable = false;`.

Lo stesso stile di finestre è usato dal wizard [new-pc](Nuovo-PC).

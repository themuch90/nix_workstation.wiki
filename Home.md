# nix_workstation

**Italiano** · [English](en-Home)

> **Avviso: progetto sperimentale, non consigliato per l'uso in produzione.**
> Proxmox VE è fornito da [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos),
> un progetto della comunità in sviluppo e non supportato da Proxmox Server
> Solutions. Usare la configurazione su macchine di test o dove
> un'interruzione è accettabile, con backup di dati e VM.

Configurazione [NixOS](https://nixos.org) modulare per workstation aziendali:
Active Directory, KDE Plasma, applicazioni da ufficio, Proxmox VE con una rete
dedicata alle VM e VM Station (console RDP/SSH in stile VMware Workstation).

Il repository `nix_workstation` è **generico**: contiene i moduli e il modello
`hosts/workstation`, nessun dato di una macchina specifica. Ogni PC ha un
repository **privato** (`nix_workstation_<pc>`) che usa quello generico come
input `base` del flake.

## Da dove partire

| Obiettivo | Pagina |
|---|---|
| installare un nuovo PC | [Installazione](Installazione) → [Nuovo PC](Nuovo-PC) |
| struttura dei repository | [Repository del PC](Repository-del-PC) |
| mantenere la configurazione | [Manutenzione](Manutenzione) |
| aggiornare pacchetti e configurazione | [Aggiornamenti](Aggiornamenti) |
| menu di gestione | [nix-tools](nix-tools) |
| modificare un'opzione | [Struttura e moduli](Struttura-e-moduli), [Modifiche frequenti](Modifiche-frequenti) |
| componenti esterni e provenienza | [Riferimenti](Riferimenti) |

## Funzioni

| Area | Descrizione | Pagina |
|---|---|---|
| Base | boot UEFI, NetworkManager con VPN, localizzazione, flakes, pulizia automatica | [Struttura e moduli](Struttura-e-moduli) |
| Utente locale | amministratore locale con sudo | [Modifiche frequenti](Modifiche-frequenti) |
| Active Directory | join al dominio, accesso con utenti AD anche fuori rete, sudo per i Domain Admins | [Active Directory](Active-Directory) |
| Desktop | KDE Plasma 6 e SDDM con l'ultimo utente precompilato | [Struttura e moduli](Struttura-e-moduli) |
| Applicazioni | Firefox, Microsoft 365, VS Code, WhatsApp, FreeRDP, Pinta, NAPS2, Haruna, OBS Studio, SolidCraft, PrusaSlicer | [Riferimenti](Riferimenti#applicazioni) |
| Proxmox VE | Web UI su `https://172.30.20.1:8006`, rete VM 172.30.20.0/24 con NAT | [Proxmox e rete VM](Proxmox-e-rete-VM) |
| VM Station | più server Proxmox, console RDP e SSH in schede | [VM Station](VM-Station) |
| Driver | firmware, grafica Intel/AMD/NVIDIA, stampanti, scanner; `driver-check` | [Driver e firmware](Driver-e-firmware) |
| Gestione | menu `sudo nix-tools` | [nix-tools](nix-tools) |
| Aggiornamenti | notifica giornaliera, `system-update`, `config-update`, `system-clean` | [Aggiornamenti](Aggiornamenti) |

Limiti noti: [Note e limiti](Note-e-limiti). Decisioni tecniche e problemi
risolti: `docs/MEMORIA.md` nel repository.

# Struttura e moduli

[English](en-Structure-and-modules)

## Repository generico

```
nix_workstation/
├── flake.nix                 # input, lib.mkHost, nixosModules.default, app new-pc
├── hosts/
│   └── workstation/          # MODELLO per i PC (copiato dal wizard)
│       ├── default.nix       # tutti i valori della macchina (my.*)
│       └── hardware-configuration.nix
├── modules/
│   ├── default.nix           # elenco dei moduli
│   ├── core/                 # boot, rete, VPN, lingua, nix
│   ├── users/local-admin.nix
│   ├── identity/active-directory.nix
│   ├── desktop/plasma.nix
│   ├── apps/                 # un file per applicazione
│   ├── virtualization/       # proxmox.nix, vm-network.nix
│   ├── vmstation/
│   ├── hardware/drivers.nix  # driver-check
│   └── maintenance/          # update-check.nix (aggiornamenti), nix-tools.nix
├── pkgs/
│   ├── vmstation/            # sorgente Python + pacchetto
│   └── new-pc/               # wizard per un nuovo PC
└── docs/MEMORIA.md           # diario tecnico
```

Il repository di ogni PC contiene solo `flake.nix`, `flake.lock` e
`hosts/<pc>/` ([Repository del PC](Repository-del-PC)).

## Regola generale

I **valori** si cambiano in `hosts/<pc>/default.nix` (blocchi `my.*`); il
**comportamento** si cambia nel modulo corrispondente del generico. Ogni
funzione si spegne con `enable = false;`.

```nix
my.apps.vscode.enable = false;                      # togli VS Code
my.virtualization.vmNetwork.prefixLength = 16;      # rete VM più grande (/16)
my.activeDirectory.allowedGroups = [ "IT" ];        # solo il gruppo IT può accedere
my.desktop.plasma.showUserList = true;              # lista utenti con avatar al login
```

## Moduli

| Modulo | Cosa fa |
|---|---|
| `my.core` | boot UEFI, NetworkManager con VPN (WireGuard, OpenVPN, OpenConnect, L2TP), lingua, tastiera, flakes, pulizia automatica |
| `my.users.localAdmin` | amministratore locale (sudo) sempre disponibile, password di root opzionale |
| `my.activeDirectory` | SSSD + adcli, login offline, sudo per gruppi/utenti AD |
| `my.desktop.plasma` | KDE Plasma 6, SDDM con l'ultimo utente, Bloc Num, Dolphin a dettagli, finestre in primo piano, Wi-Fi per tutti gli utenti |
| `my.apps.*` | Firefox, Microsoft 365, ONLYOFFICE (spento), LocalSend, VS Code, WhatsApp (ZapZap), xfreerdp, Pinta, NAPS2, Haruna, OBS Studio, SolidCraft, PrusaSlicer |
| `my.virtualization` | Proxmox VE, rete VM `vmbr1` con NAT, DHCP e DNS |
| `my.vmstation` | VM Station |
| `my.hardware.drivers` | firmware, microcodice, video, Bluetooth, stampanti, scanner |
| `my.maintenance` | `update-check`, `system-update`, `config-update`, `system-clean`, `nix-tools` |

## Aggiungere un'applicazione

Crea `modules/apps/<nome>.nix` copiando ad esempio `freerdp.nix`, aggiungilo
in `modules/apps/default.nix` e attivalo nell'host con
`my.apps.<nome>.enable = true;`. Poi vedi [Manutenzione](Manutenzione).

# Repository del PC

[English](en-PC-repository)

## Due repository

| Repository | Contenuto | Visibilità |
|---|---|---|
| `nix_workstation` (generico) | moduli `my.*`, pacchetti, modello `hosts/workstation`, wizard | uno solo, per tutti i PC |
| `nix_workstation_<pc>` | solo i dati di **quel** PC | **privato**, uno per PC |

```
nix_workstation_pc01/                 # repository privato del PC = /etc/nixos
├── flake.nix                          # input "base" = repository generico
├── flake.lock                         # versioni installate (anche di base)
└── hosts/pc01/
    ├── default.nix                    # dal modello hosts/workstation
    └── hardware-configuration.nix
```

Il `flake.nix` del PC:

```nix
{
  inputs = {
    base.url = "git+https://git.example.com/it/nix_workstation.git";

    # packages: locked here, updated only by system-update
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.05";
    proxmox-nixos.url = "github:SaumonNet/proxmox-nixos";
    solidcraft.url = "github:tangency-labs/solidcraft/v0.44.1";
    base.inputs.nixpkgs.follows = "nixpkgs";
    base.inputs.proxmox-nixos.follows = "proxmox-nixos";
    base.inputs.solidcraft.follows = "solidcraft";
  };
  outputs = { base, ... }: {
    nixosConfigurations.pc01 = base.lib.mkHost { name = "pc01"; path = ./hosts/pc01; };
  };
}
```

`base.lib.mkHost` aggiunge da sé tutti i moduli del generico: la cartella
`hosts/<pc>` contiene solo valori. I pacchetti sono dichiarati nel repository
del PC e `base` li segue (`follows`): così `config-update` aggiorna solo la
configurazione e i pacchetti cambiano solo con `system-update`
([Aggiornamenti](Aggiornamenti#solo-release-stabili)).

## Perché non un fork

- **Nessun conflitto**: il PC non modifica i file del generico, le novità
  arrivano con `nix flake update base`.
- **La configurazione del PC è salvata sul server** (`config-update` la invia)
  e il generico non riceve mai dati di una macchina.
- `flake.lock` registra quale versione del generico è installata: si torna
  indietro con `git revert` del commit di `flake.lock`.

## Versione del repository generico

`base` punta al ramo `main` del generico. `sudo config-update` lo porta
all'ultima versione; `update-check` avvisa quando ci sono novità.

Per restare su una versione precisa del generico:

```nix
inputs.base.url = "git+https://git.example.com/it/nix_workstation.git?rev=<commit>";
```

Togli `?rev=…` per tornare a seguire `main`.

Le opzioni aggiunte al generico hanno un default nei moduli: funzionano anche
senza toccare il `default.nix` del PC. Si aggiungono lì solo per cambiarle.

## Login

Entrambi i repository richiedono il login. `config-update` e `system-update`
lo cercano in quest'ordine e lo passano anche a `nix` per scaricare `base`:

1. `my.maintenance.updateCheck.gitCredentialsFile` (es. `/root/.git-credentials`);
2. **portafoglio KDE** dell'utente che ha lanciato `sudo`;
3. file `git-credentials` in una **Cassaforte KDE** aperta;
4. richiesta nel terminale, con proposta di salvarlo nel portafoglio.

Dettagli in [Aggiornamenti](Aggiornamenti#login-al-repository).

Il controllo giornaliero `update-check` gira senza portafoglio: per fargli
vedere le novità di `base` serve il file di sistema (il wizard può crearlo):

```bash
sudo install -m 600 /dev/null /root/.git-credentials
sudo nano /root/.git-credentials       # una riga: https://utente:TOKEN@git.example.com
```

```nix
my.maintenance.updateCheck.gitCredentialsFile = "/root/.git-credentials";
```

## Invio al server

`config-update` e `system-update` inviano i commit del PC **solo dopo
un'applicazione riuscita**. Serve un login con permesso di
scrittura; se l'invio non riesce i commit restano sul PC e partono al giro
successivo. Per non inviare mai: `my.maintenance.updateCheck.pushConfig = false;`.

## Cambiare gli URL dei repository

Se un repository cambia indirizzo (nuovo server, nuovo nome), gli URL si
cambiano con `sudo repo-urls` (anche da `sudo nix-tools` → SYSTEM):

```bash
sudo repo-urls                 # menu
sudo repo-urls show            # URL attuali
sudo repo-urls base https://git.example.com/it/nix_workstation.git        # repository generico
sudo repo-urls pc https://git.example.com/it/nix_workstation_pc01.git     # repository del PC
```

- **base** (repository generico): controlla che il nuovo URL sia leggibile
  (stesso login di `config-update`), lo scrive in `flake.nix` come
  `git+https://…` (anche `git@host:percorso` viene convertito), aggiorna
  `flake.lock`, verifica la configurazione e fa commit e invio. Il blocco
  prende l'ultima versione del nuovo repository: si applica al sistema con
  `sudo config-update`. Se qualcosa non va, i file tornano come prima.
- **pc** (repository del PC): cambia il remote `origin` della cartella della
  configurazione dopo averlo controllato. Se il nuovo repository è vuoto,
  propone di inviarci la configurazione del PC; altrimenti dice se i commit
  coincidono (le differenze si allineano con `sudo config-update`).

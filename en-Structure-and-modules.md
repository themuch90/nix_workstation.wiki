# Structure and modules

[Italiano](Struttura-e-moduli)

## Generic repository

```
nix_workstation/
├── flake.nix                 # inputs, lib.mkHost, nixosModules.default, new-pc app
├── hosts/
│   └── workstation/          # TEMPLATE for the PCs (copied by the wizard)
│       ├── default.nix       # all machine values (my.*)
│       └── hardware-configuration.nix
├── modules/
│   ├── default.nix           # module list
│   ├── core/                 # boot, network, VPN, locale, nix
│   ├── users/local-admin.nix
│   ├── identity/active-directory.nix
│   ├── desktop/plasma.nix
│   ├── apps/                 # one file per application
│   ├── virtualization/       # proxmox.nix, vm-network.nix
│   ├── vmstation/
│   ├── hardware/drivers.nix  # driver-check
│   └── maintenance/          # update-check.nix (updates), nix-tools.nix
├── pkgs/
│   ├── vmstation/            # Python source + package
│   └── new-pc/               # new PC wizard
└── docs/MEMORIA.md           # technical log (Italian)
```

Each PC repository contains only `flake.nix`, `flake.lock` and `hosts/<pc>/`
([PC repository](en-PC-repository)).

## General rule

**Values** are changed in `hosts/<pc>/default.nix` (`my.*` blocks);
**behaviour** is changed in the matching module of the generic repository.
Every feature can be turned off with `enable = false;`.

```nix
my.apps.vscode.enable = false;                      # remove VS Code
my.virtualization.vmNetwork.prefixLength = 16;      # larger VM network (/16)
my.activeDirectory.allowedGroups = [ "IT" ];        # only the IT group may log in
my.desktop.plasma.showUserList = true;              # user list with avatars at login
```

## Modules

| Module | What it does |
|---|---|
| `my.core` | UEFI boot, NetworkManager with VPN (WireGuard, OpenVPN, OpenConnect, L2TP), locale, keyboard, flakes, automatic cleanup |
| `my.users.localAdmin` | local administrator (sudo), always available; optional root password |
| `my.activeDirectory` | SSSD + adcli, offline login, sudo for AD groups/users |
| `my.desktop.plasma` | KDE Plasma 6, SDDM with the last user, Num Lock, Dolphin details view, new windows raised, Wi-Fi for all users |
| `my.apps.*` | Firefox, Microsoft 365, ONLYOFFICE (off), LocalSend, VS Code, WhatsApp (ZapZap), xfreerdp, Pinta, NAPS2, Haruna, OBS Studio, SolidCraft, PrusaSlicer |
| `my.virtualization` | Proxmox VE, `vmbr1` VM network with NAT, DHCP and DNS |
| `my.vmstation` | VM Station |
| `my.hardware.drivers` | firmware, microcode, graphics, Bluetooth, printers, scanners |
| `my.maintenance` | `update-check`, `system-update`, `config-update`, `system-clean`, `nix-tools` |

## Adding an application

Create `modules/apps/<name>.nix`, for example by copying `freerdp.nix`, add it
to `modules/apps/default.nix` and enable it in the host with
`my.apps.<name>.enable = true;`. Then see [Maintenance](en-Maintenance).

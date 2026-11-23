# Notes and limits

[Italiano](Note-e-limiti)

## Project status

The configuration is experimental and **not recommended for production use**:

- Proxmox VE is not installed in its official form (Debian) but through
  [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos), a community
  project under development and not supported by Proxmox Server Solutions.
  For production environments use the official
  [Proxmox VE](https://www.proxmox.com/proxmox-virtual-environment)
  installation with a subscription.
- proxmox-nixos supports only its own nixpkgs version: do not add
  `inputs.nixpkgs.follows` to `proxmox-nixos`.
- Some components are compiled locally or patched compared to nixpkgs: see
  [References](en-References#locally-compiled-components).

## Security

- The generic template contains the public password `CHANGEME`. The wizard
  replaces it with a SHA-512 hash; hashes can be attacked offline, so use
  strong passwords and keep the PC repository **private**.
- Root password login over SSH is disabled.

## Operation

- **Offline login:** available only to users who have already logged in on
  the network at least once on that PC.
- **Clock:** Kerberos tolerates at most 5 minutes of difference with the
  domain controller; if the join fails, check `timedatectl`.
- **Embedded console:** xfreerdp is an X11 client and VM Station uses X11
  (XWayland also in the Plasma Wayland session). If embedding does not work
  with a VM, turn off *Show the console inside VM Station*: the console opens
  in a separate window.
- **SolidCraft** has no binary cache: the first build takes about 30 minutes
  and 1 GB of dependencies.
- **nixpkgs updates:** if a package or option name changes, `nixos-rebuild`
  reports the file and line of the module to fix.

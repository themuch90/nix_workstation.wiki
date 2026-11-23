# Proxmox e rete VM

[English](en-Proxmox-and-VM-network)

## Proxmox VE

- Fornito da [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos), progetto della comunità non supportato da
  Proxmox Server Solutions ([Note e limiti](Note-e-limiti#stato-del-progetto)).
  Documentazione d'uso: [Proxmox VE](https://pve.proxmox.com/pve-docs/).
- Web UI: **https://172.30.20.1:8006** (anche `https://localhost:8006`).
- Accesso: l'amministratore locale con la sua password, realm **Linux PAM**.
  Il servizio `pve-admin-users` lo rende Administrator a ogni avvio
  (`my.virtualization.proxmox.adminUsers`).
- **root@pam**: di default root **non ha password**. Proxmox permette solo a
  root alcune operazioni (USB/PCI passthrough di dispositivi reali, restore di
  backup che li contengono). Per abilitarlo:

  ```bash
  nix-shell -p mkpasswd --run 'mkpasswd -m sha-512'   # stampa l'hash
  ```

  ```nix
  my.users.localAdmin.rootHashedPassword = "$6$...";   # l'hash stampato sopra
  ```

  poi `sudo config-update`. Via SSH root resta bloccato con password.
- L'IP di Proxmox è quello del bridge (`172.30.20.1`): **non cambia** se il PC
  passa da cavo a Wi-Fi o va fuori ufficio.
- ISO e dischi: storage `local` (`/var/lib/vz`). Le ISO si caricano da
  *local → ISO Images → Upload*.
- Storage NFS: opzione `nfsClient`.

## Rete VM 172.30.20.0/24

```
  Internet / LAN ufficio / Wi-Fi casa
              │
     ┌────────┴──────────┐   NAT su qualunque interfaccia esterna
     │   HOST NixOS      │
     │ vmbr1 172.30.20.1 │── DHCP + DNS (dnsmasq), gateway delle VM
     └────────┬──────────┘
       ┌──────┼──────┐
     VM-A   VM-B   VM-C     172.30.20.100 – 172.30.20.250 (DHCP)
```

- DHCP e DNS sono forniti da [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html).
- Le VM si parlano tra loro, raggiungono l'host e Internet.
- Nomi DNS: `<hostname-vm>.vm.lan`, l'host è `host.vm.lan`. Le VM risolvono
  anche i nomi del dominio AD.
- Alla creazione di una VM: **Network → Bridge `vmbr1`**, modello `VirtIO`.
- IP fissi (consigliato per RDP):

  ```nix
  my.virtualization.vmNetwork.dhcp.staticLeases = [
    { mac = "BC:24:11:AA:BB:01"; ip = "172.30.20.10"; name = "win11"; }
  ];
  ```

- Dalla LAN esterna le VM **non** sono raggiungibili (NAT). Se serve:
  `networking.nat.forwardPorts` in `vm-network.nix`.

## Preparare una VM Windows per RDP

1. In Proxmox: *Options → QEMU Guest Agent → Enabled*.
2. In Windows: driver VirtIO e *QEMU guest agent* (ISO [virtio-win](https://github.com/virtio-win/virtio-win-pkg-scripts)).
3. *Impostazioni → Sistema → Desktop remoto → Attiva*.

Per VM Linux: `qemu-guest-agent` + un server RDP (`xrdp`), oppure SSH.
Le console si aprono con [VM Station](VM-Station).

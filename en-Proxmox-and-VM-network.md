# Proxmox and VM network

[Italiano](Proxmox-e-rete-VM)

## Proxmox VE

- Provided by [proxmox-nixos](https://github.com/SaumonNet/proxmox-nixos), a community project not supported by
  Proxmox Server Solutions ([Notes and limits](en-Notes-and-limits#project-status)).
  User documentation: [Proxmox VE](https://pve.proxmox.com/pve-docs/).
- Web UI: **https://172.30.20.1:8006** (also `https://localhost:8006`).
- Login: the local administrator with its password, realm **Linux PAM**. The
  `pve-admin-users` service makes it Administrator at every boot
  (`my.virtualization.proxmox.adminUsers`).
- **root@pam**: by default root has **no password**. Proxmox allows some
  operations only to root (USB/PCI passthrough of real devices, restoring
  backups that contain them). To enable it:

  ```bash
  nix-shell -p mkpasswd --run 'mkpasswd -m sha-512'   # prints the hash
  ```

  ```nix
  my.users.localAdmin.rootHashedPassword = "$6$...";   # the hash printed above
  ```

  then `sudo config-update`. Over SSH root stays blocked for passwords.
- The Proxmox IP is the bridge one (`172.30.20.1`): it **does not change**
  when the PC moves from cable to Wi-Fi or leaves the office.
- ISOs and disks: `local` storage (`/var/lib/vz`). Upload ISOs from
  *local → ISO Images → Upload*.
- NFS storage: `nfsClient` option.

## VM network 172.30.20.0/24

```
  Internet / office LAN / home Wi-Fi
              │
     ┌────────┴──────────┐   NAT on any external interface
     │   NixOS HOST      │
     │ vmbr1 172.30.20.1 │── DHCP + DNS (dnsmasq), VM gateway
     └────────┬──────────┘
       ┌──────┼──────┐
     VM-A   VM-B   VM-C     172.30.20.100 – 172.30.20.250 (DHCP)
```

- VMs talk to each other, reach the host and the Internet.
- DNS names: `<vm-hostname>.vm.lan`, the host is `host.vm.lan`. VMs also
  resolve the AD domain names.
- When creating a VM: **Network → Bridge `vmbr1`**, `VirtIO` model.
- Fixed IPs (recommended for RDP):

  ```nix
  my.virtualization.vmNetwork.dhcp.staticLeases = [
    { mac = "BC:24:11:AA:BB:01"; ip = "172.30.20.10"; name = "win11"; }
  ];
  ```

- VMs are **not** reachable from the external LAN (NAT). If needed:
  `networking.nat.forwardPorts` in `vm-network.nix`.

## Preparing a Windows VM for RDP

1. In Proxmox: *Options → QEMU Guest Agent → Enabled*.
2. In Windows: VirtIO drivers and the *QEMU guest agent* ([virtio-win](https://github.com/virtio-win/virtio-win-pkg-scripts) ISO).
3. *Settings → System → Remote Desktop → On*.

For Linux VMs: `qemu-guest-agent` + an RDP server (`xrdp`), or SSH.
Consoles are opened with [VM Station](en-VM-Station).

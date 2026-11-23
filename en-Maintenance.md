# Maintenance

[Italiano](Manutenzione)

Three kinds of change, each in its own place.

## 1. Changes for all PCs → generic repository

Modules, new applications, fixes and new options are developed in the
`nix_workstation` repository.

1. Edit the modules in `modules/` (see [Structure and modules](en-Structure-and-modules)).
2. **Test on a PC without committing**, pointing `base` to the local copy:

   ```bash
   sudo nixos-rebuild test --flake /etc/nixos#pc01 --override-input base /home/user/nix_workstation
   ```

   `test` is not permanent: the previous version comes back at reboot.
3. Commit and push the generic repository.
4. On every PC `update-check` notifies you; `sudo config-update` installs.

Rules:

- **never machine values** in the generic repository (hostname, domain,
  users, bus IDs, passwords): only defaults and commented examples;
- a new option must have a **sensible default**, so existing PCs work
  unchanged;
- if you add an option to the `hosts/workstation/default.nix` template and the
  wizard must fill it in, update `pkgs/new-pc/new-pc.sh`: the wizard stops with
  a message if it cannot find the text it expects in the template.

## 2. Changes for one PC → PC repository

Name, users, passwords, domain, drivers, applications on or off:
`hosts/<pc>/default.nix` in the PC repository.

- **On the PC:** `sudo nix-tools` → *Edit this PC's configuration*
  (edit this PC's configuration), or `sudo nano /etc/nixos/hosts/<pc>/default.nix`;
  then `sudo config-update` (applies and pushes to the server).
- **From another PC:** clone `nix_workstation_<pc>`, edit, push; then on the
  PC `sudo config-update`.

## 3. Packages → `system-update`

nixpkgs, Proxmox, SolidCraft: `sudo system-update` on each PC when
`update-check` reports it (see [Updates](en-Updates)).

## Rolling back

| What | How |
|---|---|
| last build | `sudo nix-tools` → *Rollback*, or the previous version in the boot menu |
| a generic version | in the PC repository: `git revert` the `flake.lock: configurazione generica …` commit, then `sudo nixos-rebuild switch --flake /etc/nixos#<pc>` |
| a PC change | `git revert` the commit in the PC repository, then `sudo config-update` |

## A new PC

[New PC (wizard)](en-New-PC).

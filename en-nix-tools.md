# Management menu: `sudo nix-tools`

[Italiano](nix-tools)

A text menu (in English, buttons and `nmtui` included, whatever the system language) collects all the management commands (arrows +
Enter, Esc to quit):

| Section | Entries |
|---|---|
| UPDATES | `config-update`, `update-check`, `system-update`, apply the local configuration, try it without making it permanent |
| VERSIONS | **rollback to the previous version**, pick any version from the list, `system-clean` |
| DIAGNOSTICS | failed services and boot log, `driver-check`, live log |
| AD DOMAIN | `ad-status`, check a user's groups/sudo, restart SSSD/nscd, clear the SSSD cache, `ad-join` |
| SYSTEM | network and Wi-Fi (`nmtui`), enable or disable applications ([app-manager](en-Common-changes#enabling-or-disabling-applications)), edit this PC's configuration, repository status, repository URLs ([repo-urls](en-PC-repository#changing-the-repository-urls)), restart the login screen, reboot/power off |

**Rollback** (and picking a version) activates the chosen version immediately
and makes it the default for the next boots too. The files in `/etc/nixos` do
not change: the next update applies the current configuration again. If the
PC does not boot at all, choose the previous version in the boot menu
(systemd-boot).

*Edit this PC's configuration* opens
`/etc/nixos/hosts/<pc>/default.nix` and offers to apply it right away.

It also works from the text console (**Ctrl+Alt+F3**) when the graphics do not
start. Disable it with `my.maintenance.nixTools.enable = false;`.

The [new-pc](en-New-PC) wizard uses the same dialog style.

# Updates

[Italiano](Aggiornamenti)

Two independent kinds of update. Neither starts by itself: the system
notifies you, you decide when to install.

| Command | What it updates |
|---|---|
| `sudo system-update` | **packages**: all flake inputs (nixpkgs, Proxmox, SolidCraft and, in a PC repository, also `base`) |
| `sudo config-update` | **configuration**: pulls the PC repository and brings `base` to the latest generic version |

## Daily check: `update-check`

Every day at 10:00 (or at boot, if the PC was off) it compares every flake
input with the latest online version and sends a **desktop notification**
with the changes and a compare link. It installs nothing.

The notification **stays on screen until you close it** and, as long as the
updates are not installed, it **comes back at every login** (even if nobody
was logged in during the check). `sudo system-update` clears it. For a normal
notification that disappears by itself:
`my.maintenance.updateCheck.persistentNotification = false;`.

```bash
update-check                          # manual check
cat /var/lib/update-check/report.txt  # last result
journalctl -u update-check            # log
```

In a PC repository it also checks `base`, which needs `gitCredentialsFile`
([PC repository](en-PC-repository#login)).
Time and recipients: `my.maintenance.updateCheck.time` / `.notifyUsers`.

## Packages: `system-update`

```bash
sudo system-update
```

Saves a copy of `flake.lock` (`flake.lock.bak-<date>`), moves the inputs
pinned to a release to the latest stable release (see below), updates all
inputs, applies and (PC repository) commits `flake.nix` and `flake.lock` and
pushes them. Then it keeps the running version and the **2 previous** ones,
deletes the others and frees the space
(`my.maintenance.updateCheck.keepPrevious`, at least 2). If something
goes wrong: choose the previous version in the boot menu, or `sudo nix-tools`
→ *Rollback*.

### Stable releases only

SolidCraft is pinned to a release tag (`github:tangency-labs/solidcraft/v0.44.1`),
not to the main branch: prereleases (`-rc` release candidates, `-nightly`
builds) are never installed.

- `update-check` compares the tag with the latest stable release published on
  GitHub (*latest release*, which excludes prereleases and drafts) and reports
  it as `• solidcraft: v0.44.1 → v0.45.0 (stable release)`;
- `system-update` replaces the tag in `flake.nix` with the new one and installs it.

This applies to every `github:` input of the PC's `flake.nix` whose reference
is a version number (`v1.2.3` or `1.2.3`); tags with a suffix are never
treated as releases. Proxmox (proxmox-nixos) publishes no releases and follows
its main branch; nixpkgs follows the stable `nixos-26.05` branch.

## Configuration: `config-update`

```bash
sudo config-update                # save, pull, update base, apply, push
sudo config-update --no-switch    # only pull and update, do not apply
```

1. saves the changes made on the PC in a commit (`configurazione locale …`);
2. pulls the PC repository and replays the local changes on top;
3. brings `base` to the latest generic version (commit `flake.lock: configurazione generica …`);
4. applies with `nixos-rebuild switch`;
5. only if that succeeds, pushes the commits to the server.

After every successful apply, `config-update`, `system-update`, `app-manager` and
`config-sync` restart the Plasma panel of the logged-in users (the panel
flickers for a moment, windows stay open): restarting the system services can
leave the panel stuck at 100% CPU (Power and Battery widget). By hand:
`systemctl --user restart plasma-plasmashell`.

## Automatic and remote alignment: `config-sync`

To manage the PCs from the server: change a PC's configuration on git (e.g.
`onlyoffice.enable = true;` in `hosts/<pc>/default.nix` of its repository)
and the PC aligns by itself, without going to the PC.

```nix
# the PC's hosts/<pc>/default.nix
my.maintenance.updateCheck.gitCredentialsFile = "/root/.git-credentials";
my.maintenance.configSync = {
  enable = true;
  interval = "15min";    # how often the PC repository is checked
};
```

- every 15 minutes it checks the PC repository for new commits; if there are
  any it runs `config-update` (which also updates `base`), then keeps the
  running version and the 2 previous ones, deletes the others, frees the
  space and notifies the logged-in users;
- it runs as root: the PC user does not need to be an administrator;
- if it fails (configuration error, conflict with local changes, network)
  the system stays as it was, a conflict is cancelled and the same commit is
  not tried again: it tries again at the next commit;
- it needs a saved login: `/root/.git-credentials` with a **token per PC**
  (read and write on the PC repository, read on the generic one), e.g.
  `https://user:TOKEN@git.example.com`; the KDE Vault is not available
  without a session.

To skip the wait, from your PC:

```bash
remote-update pc01 pc02          # ssh + sudo config-sync --force on each PC
remote-update -u admin pc01      # with another administrator user
```

It asks for the sudo password of each PC (or uses the SSH key) and lists
the aligned and the failed PCs at the end. `sudo config-sync` works with the
timer off too; the timer log: `journalctl -u config-sync`.

## Repository login

If the git server requires a login, the scripts look for it in this order,
never storing it in plain text in the repository:

1. the system file `my.maintenance.updateCheck.gitCredentialsFile`
   (e.g. `/root/.git-credentials`, mode 600);
2. the **KDE wallet** (KWallet) of the user who ran `sudo`;
3. a `git-credentials` file in an open **KDE Vault**;
4. a prompt in the terminal. If the download succeeds it asks whether to save
   user and password in the KDE wallet (`[Y/n]`, Enter = yes).

Wallet credentials rejected (password changed): it asks again and offers to
save them. They are shown and deleted in *KWalletManager* (entry
"Configurazione NixOS: git …").

**With a KDE Vault** (Plasma Vault): create a vault (*Vaults* icon in the
panel), open it and create a `git-credentials` file inside:

```
https://user:TOKEN@git.example.com
```

A personal access token is recommended instead of the password. The script reads it as the
`sudo` user, only while the vault is open. File name:
`my.maintenance.updateCheck.vaultCredentialsFile` (empty = disabled).

## If a conflict appears

It only happens if **the same lines** of the same file changed both on the PC
and on the server. The command stops and lists the files:

```bash
cd /etc/nixos
sudo nano hosts/pc01/default.nix
```

Look for the `<<<<<<<`, `=======`, `>>>>>>>` blocks, keep the right part,
delete the marker lines, then:

```bash
sudo git add hosts/pc01/default.nix
sudo GIT_EDITOR=true git -c user.name=locale -c user.email=locale@localhost rebase --continue
sudo config-update
```

To go back to how it was: `sudo git rebase --abort`.

## Removing old versions: `system-clean`

Every build creates a new version (generation) that stays on disk and in the
boot menu.

```bash
sudo system-clean          # lists versions, asks how many to keep, confirms
sudo system-clean 3        # keeps the last 3 (asks for confirmation)
sudo system-clean 3 -y     # keeps the last 3 without asking
```

The running version is never removed. Afterwards it frees the space
(`nix-store --gc`) and updates the boot menu. Default suggestion:
`my.maintenance.updateCheck.keepGenerations` (5). `system-update` and
`config-sync` already clean up by themselves (they keep the running version
and 2 previous ones). The weekly cleanup
(`nix.gc`), which removes versions older than 14 days, stays active too.

## Tips

- Work on `/etc/nixos` **as root** (`sudo -i`): avoids *dubious ownership*.
- Change only the **values** in the `my.*` blocks; put larger customizations
  in a new file, e.g. `hosts/pc01/local.nix`, imported from `default.nix`.

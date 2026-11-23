# PC repository

[Italiano](Repository-del-PC)

## Two repositories

| Repository | Content | Visibility |
|---|---|---|
| `nix_workstation` (generic) | `my.*` modules, packages, `hosts/workstation` template, wizard | one, shared by all PCs |
| `nix_workstation_<pc>` | only the data of **that** PC | **private**, one per PC |

```
nix_workstation_pc01/                 # private PC repository = /etc/nixos
├── flake.nix                          # "base" input = generic repository
├── flake.lock                         # installed versions (base included)
└── hosts/pc01/
    ├── default.nix                    # from the hosts/workstation template
    └── hardware-configuration.nix
```

The PC's `flake.nix`:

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

`base.lib.mkHost` adds all the generic modules by itself: the `hosts/<pc>`
folder contains only values. The packages are declared in the PC repository
and `base` follows them (`follows`): `config-update` then updates only the
configuration and packages change only with `system-update`
([Updates](en-Updates#stable-releases-only)).

## Why not a fork

- **No conflicts**: the PC does not modify the generic files; new versions
  arrive with `nix flake update base`.
- **The PC configuration is stored on the server** (`config-update` pushes it)
  and the generic repository never receives machine data.
- `flake.lock` records which generic version is installed: roll back with a
  `git revert` of the `flake.lock` commit.

## Generic repository version

`base` points to the `main` branch of the generic repository. `sudo
config-update` brings it to the latest version; `update-check` notifies you
when there is something new.

To stay on a specific generic version:

```nix
inputs.base.url = "git+https://git.example.com/it/nix_workstation.git?rev=<commit>";
```

Remove `?rev=…` to follow `main` again.

Options added to the generic repository have a default in the modules: they
work without touching the PC's `default.nix`. Add them there only to change
them.

## Login

Both repositories require a login. `config-update` and `system-update` look
for it in this order and also pass it to `nix` to fetch `base`:

1. `my.maintenance.updateCheck.gitCredentialsFile` (e.g. `/root/.git-credentials`);
2. the **KDE wallet** of the user who ran `sudo`;
3. a `git-credentials` file in an open **KDE Vault**;
4. a prompt in the terminal, offering to save it in the wallet.

Details in [Updates](en-Updates#repository-login).

The daily `update-check` runs without a wallet: to see `base` updates it
needs the system file (the wizard can create it):

```bash
sudo install -m 600 /dev/null /root/.git-credentials
sudo nano /root/.git-credentials       # one line: https://user:TOKEN@git.example.com
```

```nix
my.maintenance.updateCheck.gitCredentialsFile = "/root/.git-credentials";
```

## Pushing to the server

`config-update` and `system-update` push the PC commits **only after a
successful build**. It needs a login with write access;
if the push fails the commits stay on the PC and go out the next time. To
never push: `my.maintenance.updateCheck.pushConfig = false;`.

## Changing the repository URLs

If a repository moves (new server, new name), change the URLs with
`sudo repo-urls` (also from `sudo nix-tools` → SYSTEM):

```bash
sudo repo-urls                 # menu
sudo repo-urls show            # current URLs
sudo repo-urls base https://git.example.com/it/nix_workstation.git        # generic repository
sudo repo-urls pc https://git.example.com/it/nix_workstation_pc01.git     # PC repository
```

- **base** (generic repository): checks that the new URL can be read (same
  login as `config-update`), writes it to `flake.nix` as `git+https://…`
  (`git@host:path` is converted too), updates `flake.lock`, checks the
  configuration, then commits and pushes. The lock takes the latest version
  of the new repository: it is applied to the system by `sudo config-update`.
  If anything fails, the files are put back as they were.
- **pc** (PC repository): changes the `origin` remote of the configuration
  folder after checking it. If the new repository is empty, it offers to push
  this PC's configuration into it; otherwise it tells whether the commits
  match (differences are aligned by `sudo config-update`).

# Common changes

[Italiano](Modifiche-frequenti)

The examples use the PC `pc01`: replace it with your PC name (the folder in
`/etc/nixos/hosts/`).

## Applying a change

```bash
sudo nano /etc/nixos/hosts/pc01/default.nix
sudo config-update                 # applies and pushes to the server
```

Or from `sudo nix-tools` → *Edit this PC's configuration*.

**Try before applying** (reverted at reboot):

```bash
cd /etc/nixos && sudo git add -A
sudo nixos-rebuild test --flake /etc/nixos#pc01
```

## Changing the local administrator password

```bash
nix-shell -p mkpasswd --run 'mkpasswd -m sha-512'
```

Paste the hash into `my.users.localAdmin.hashedPassword` and apply.
(`passwd` has no permanent effect: users are declarative.)

## Root password (Proxmox Web UI as root@pam)

Same command, hash into `my.users.localAdmin.rootHashedPassword`.

## Renaming the PC

Change `my.core.hostName` (max 15 characters: letters, digits, hyphen), apply
and run `sudo ad-join administrator` again. The flake profile
(`/etc/nixos#pc01`) and the `hosts/pc01` folder stay the same.

## Enabling or disabling applications

```bash
sudo app-manager                          # check list
sudo app-manager list                     # state of every application
sudo app-manager enable bambustudio       # enable (also several)
sudo app-manager disable whatsapp         # disable
```

It is also in `sudo nix-tools` → *Enable or disable applications*. It lists all
the applications of the `my.apps.*` modules and VM Station, including those
turned off at installation (e.g. ONLYOFFICE, Bambu Studio). For each change it:

1. changes the `enable` lines in `hosts/<pc>/default.nix` (enabled, disabled,
   commented or missing);
2. checks with Nix that the result is the intended one;
3. applies with `nixos-rebuild switch`;
4. only if that works, commits and pushes to the server (like `config-update`);
   if something goes wrong the file is put back as it was.

SolidCraft and Bambu Studio are compiled on the PC: the first build takes a
long time ([References](en-References#locally-compiled-components)).

Features that are not applications are turned off by hand in the PC file:

```nix
my.virtualization.proxmox.enable = false;
```

## Drivers

`sudo driver-check` and paste the suggested block → [Drivers and firmware](en-Drivers-and-firmware).

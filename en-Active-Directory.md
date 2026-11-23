# Active Directory

[Italiano](Active-Directory)

Integration based on [SSSD](https://sssd.io) (`ad` provider),
[adcli](https://gitlab.freedesktop.org/realmd/adcli) for the join and
[MIT Kerberos](https://web.mit.edu/kerberos/).

## Joining the domain

With the PC on the company network (DNS = domain controller):

```bash
# check that the domain is reachable
host -t SRV _ldap._tcp.example.local

# join (asks for the AD account password)
sudo ad-join administrator
#   into a specific OU:
sudo ad-join administrator "OU=Computers,OU=Site,DC=example,DC=local"

# check
ad-status
id john.doe
```

Then log out and, at the login screen, type `john.doe` + password (**only the
name**, not `DOMAIN\user`).

Leaving the domain: `sudo ad-leave administrator`.

## How it works

- The **first login** of each domain user must happen on the company network
  (or VPN). SSSD caches the password.
- From then on the user can log in **also offline**, with no expiry
  (`my.activeDirectory.offlineDays = 0`). Back on the network the cache syncs
  by itself (also after a password change).
- SDDM **remembers the last user**: the name is already filled in at the login
  screen, only the password is needed. Overwrite the name for another account.
- `/home/<user>` is created at the first login.
- *Domain Admins* members can use `sudo` (`sudoGroups`, lowercase); single
  users with `sudoUsers`.
- Firefox does Kerberos SSO on the domain's sites.

## Options

```nix
my.activeDirectory = {
  enable = true;
  domain = "example.local";              # DNS domain (lowercase)
  # realm = "EXAMPLE.LOCAL";             # default: domain in uppercase
  # domainControllers = [ "dc01.example.local" ];  # empty = DNS autodiscovery
  sudoGroups = [ "domain admins" ];
  # sudoUsers = [ "john.doe" ];
  # allowedGroups = [ "workstation-users" ];       # empty = everyone
};
```

## Common problems

| Symptom | Fix |
|---|---|
| join fails | Kerberos needs less than 5 minutes of clock difference with the DC: `timedatectl` |
| `id user: no such user` after a hard power-off | `sudo nix-tools` → *Restart SSSD and nscd* |
| login succeeds but the screen stays black | `DOMAIN\user` was typed: use just `user` |
| groups or sudo not updated | `sudo nix-tools` → *Clear the SSSD cache* (needs the company network) |

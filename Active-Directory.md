# Active Directory

[English](en-Active-Directory)

Integrazione basata su [SSSD](https://sssd.io) (provider `ad`),
[adcli](https://gitlab.freedesktop.org/realmd/adcli) per il join e
[MIT Kerberos](https://web.mit.edu/kerberos/).

## Join al dominio

Con il PC collegato alla rete aziendale (DNS = controller di dominio):

```bash
# verifica che il dominio sia raggiungibile
host -t SRV _ldap._tcp.example.local

# join (chiede la password dell'account AD)
sudo ad-join administrator
#   in una OU specifica:
sudo ad-join administrator "OU=Computer,OU=Sede,DC=example,DC=local"

# verifica
ad-status
id mario.rossi
```

Poi esci e, nella schermata di login, scrivi `mario.rossi` + password
(**solo il nome**, non `DOMINIO\utente`).

Uscita dal dominio: `sudo ad-leave administrator`.

## Come funziona

- Il **primo accesso** di ogni utente di dominio deve avvenire in rete
  aziendale (o VPN). La password viene messa in cache da SSSD.
- Dagli accessi successivi l'utente può entrare **anche fuori rete**, senza
  scadenza (`my.activeDirectory.offlineDays = 0`). Al rientro in rete la cache
  si riallinea da sola (anche dopo un cambio password).
- SDDM **ricorda l'ultimo utente**: alla schermata di login il nome è già
  compilato ed è sufficiente la password. Per un altro account si sovrascrive il nome.
- La home `/home/<utente>` viene creata al primo login.
- I membri di *Domain Admins* possono usare `sudo` (`sudoGroups`, in
  minuscolo); singoli utenti con `sudoUsers`.
- Firefox fa SSO Kerberos sui siti del dominio.

## Opzioni

```nix
my.activeDirectory = {
  enable = true;
  domain = "example.local";              # dominio DNS (minuscolo)
  # realm = "EXAMPLE.LOCAL";             # default: domain in maiuscolo
  # domainControllers = [ "dc01.example.local" ];  # vuoto = autodiscovery DNS
  sudoGroups = [ "domain admins" ];
  # sudoUsers = [ "mario.rossi" ];
  # allowedGroups = [ "workstation-users" ];       # vuoto = tutti
};
```

## Problemi comuni

| Sintomo | Soluzione |
|---|---|
| join fallisce | Kerberos vuole meno di 5 minuti di differenza con il DC: `timedatectl` |
| `id utente: no such user` dopo uno spegnimento brutale | `sudo nix-tools` → *Restart SSSD and nscd* |
| login riuscito ma schermo nero | si è scritto `DOMINIO\utente`: usare solo `utente` |
| gruppi o sudo non aggiornati | `sudo nix-tools` → *Clear the SSSD cache* (serve la rete aziendale) |

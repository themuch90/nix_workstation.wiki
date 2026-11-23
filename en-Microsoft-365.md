# Microsoft 365

[Italiano](Microsoft-365)

Microsoft 365 is not available as a native Linux application: the
`modules/apps/office365.nix` module installs [Microsoft Edge](https://www.microsoft.com/edge) and puts Microsoft 365 in the KDE menu, each app
with its own window and icon:

- **Word, Excel, PowerPoint, OneDrive, OneNote**: menu entries with the
  official icon that open Edge in app mode. Microsoft offers no installable web
  app for these services (Edge would only create a placeholder without an
  icon).
- **Outlook, Teams**: web apps installed by Edge through a policy, with
  notifications. They appear at each user's first Edge start.

1. Open **Microsoft Edge** once and sign in with the company Microsoft 365
   account: the sign-in is shared by all apps.
2. If Outlook or Teams do not appear, check on `edge://policy` that
   `WebAppInstallForceList` is "OK".

Choosing the apps in `hosts/<pc>/default.nix`:

```nix
my.apps.office365.apps = [ "word" "excel" "outlook" "teams" ];  # also "onenote"
```

Limits: needs Internet; no VBA macros or COM add-ins. For the full desktop
Office, use a Windows VM with
[WinApps](https://github.com/winapps-org/winapps) (RemoteApp via xfreerdp).

ONLYOFFICE is still available (`modules/apps/onlyoffice.nix`) but commented
out in the host configuration: remove the `#` from
`onlyoffice.enable = true;` to turn it back on, for example to open documents
offline.

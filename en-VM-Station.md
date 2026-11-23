# VM Station

[Italiano](VM-Station)

An interface in the style of VMware Workstation Pro, in **Italian, English,
Spanish or French** (follows the system language; change it in *File →
Preferences → Language*, applied at the next start). Start it from the
application menu (**VM Station**) or with `vmstation`.

```
┌ File  VM  View  Help ──────────────────────────────────────────────────┐
│ ▶ Start ■ Stop ⏸ Suspend ⟳ Reboot │ 🖥 Console ✕ Disconnect ⛶         │
├──────────────┬─────────────────────────────────────────────────────────┤
│ Library      │ [Home] [win11 ×] [ubuntu ×]                             │
│ 🔍 Search... │                                                         │
│ ▾ Proxmox VE │        RDP console of the VM embedded in the tab        │
│   ▶ win11    │        (xfreerdp, resolution follows the window)        │
│   ■ ubuntu   │                                                         │
│ ▾ Connections│                                                         │
│   🖥 server01 │                                                         │
└──────────────┴─────────────────────────────────────────────────────────┘
```

Features:

- **Multiple Proxmox servers**: added, edited and removed from the **Home**
  tab (name, URL, user, token). In the Library each server has its VMs and
  containers, with the state refreshed every 5 s.
- **Click on a server** → summary as in Proxmox, for each node: state,
  version, CPU, load, memory, swap, system disk, uptime, running VMs, storage
  with usage bars.
- **Click on a VM** → summary of the machine: state, CPU, memory, disk,
  operating system, network, uptime, notes. It is a *preview* tab: selecting
  another VM replaces it. Double-click or opening the console keeps it.
- Start / Stop / Shut down / Reboot / Suspend / Resume (toolbar, menu and right click).
- **Open console** (`Ctrl+Enter`): IP from the guest agent (prefers the VM
  network, 172.30.20.x) or the one set by hand; the console is embedded in
  the tab.
- Full screen `Ctrl+Alt+Enter` (the toolbar stays visible to leave it).
- Manual RDP or SSH connections to any host (`Ctrl+N`).
- **Connection settings** for every VM or connection: type (RDP or SSH),
  host, port, **own user and password**, domain (RDP), SSH login with
  password or **key**, extra arguments, console in a tab or in a separate window.

**Password per connection.** Each connection has its own user and password.
The password is stored in the **KDE wallet** (KWallet), never in the
configuration file: set it in *Connection settings* or at the first
connection with **Remember user and password**. If the RDP connection fails
(password changed) it is asked again; *Forget the saved password* deletes it.
Without a wallet the password stays in memory until the app is closed.

**SSH terminal** (for machines without a desktop; LXC containers already use
SSH): terminal in the tab with readable fonts, dark theme, 10,000 lines of
history, `Ctrl+Shift+C` / `Ctrl+Shift+V` for copy/paste. Unchecking
*Terminal inside VM Station* opens **Konsole** in a window instead (tabs,
profiles, search). With a saved password the login is automatic (`sshpass`);
without one, the keys in `~/.ssh` / ssh-agent are used or the password is
asked in the terminal. Font and size: *Preferences → SSH terminal*.

**SSH login with a key.** In *Connection settings* choose
*Authentication: SSH key*: the password is no longer asked or used.

1. *SSH key*: empty = standard keys in `~/.ssh` and ssh-agent, or *Browse...*
   for a file, or *Generate key...* (ed25519 in `~/.ssh/id_ed25519`, optional
   passphrase).
2. **Copy SSH key to the machine** (*VM* menu, right click or the *Copy SSH
   key* button in the tab): runs `ssh-copy-id` in the terminal, using the
   password once. If it succeeds, the connection switches to key login by
   itself.

If the key has a passphrase, `ssh` asks for it in the terminal (or takes it
from the ssh-agent).

## RDP options (FreeRDP)

The RDP console is `xfreerdp` ([FreeRDP](https://www.freerdp.com) 3). The main options are **check
boxes** in *Connection settings → RDP options* (hover over a box to see the
matching xfreerdp option):

| Check box | Default | Option |
|---|---|---|
| Adapt the resolution to the window | ✅ | `/dynamic-resolution` |
| Shared clipboard (copy/paste) | ✅ | `+clipboard` |
| PC home folder inside the VM | ✅ | `+home-drive` |
| VM audio on the PC | ✅ | `/sound` |
| Automatic reconnection | ✅ | `+auto-reconnect` |
| Accept the VM certificate without asking | ✅ | `/cert:ignore` |
| PC microphone | | `/microphone` |
| PC printers | | `/printer` |
| Smart card / digital signature | | `/smartcard` |
| Smooth graphics (H.264) | | `/gfx` |
| Scale the image instead of changing resolution | | `/smart-sizing` (excludes the first one) |
| All monitors (console in a window only) | | `+multimon` |
| Text and icon size in Windows (100–200%) | 100% | `/scale-desktop:N` |

**Keyboard:** the RDP console always uses the system keyboard layout
(`my.core.keyboardLayout`, e.g. Italian → `/kbd:layout:0x00000410`), so the
keys match even if Windows is set differently. Another layout can be forced,
or this can be turned off, in *File → Preferences → Keyboard in the VM*.

**First connection:** the first time you open the console of a Proxmox VM,
*Connection settings* opens first (type, user, password, options), then the
connection starts.

The check box defaults are changed in *File → Preferences → Default RDP
options*. They apply to all connections, except for the boxes changed by hand
in a connection.

For everything else there is the **Extra arguments** field (advanced), in the
connection or in the Preferences for all of them. Separate options with a
space; duplicates are removed automatically. Syntax: `/option:value`,
`+option` to enable, `-option` to disable. Full list: `xfreerdp /?` or the [FreeRDP documentation](https://github.com/FreeRDP/FreeRDP/wiki/CommandLineInterface-(3.x)).

VM Station already sets server and port (`/v:`), user (`/u:`), password
(`/p:`), domain (`/d:`), title (`/t:`), size (`/size:`) and embedding in the
tab (`/parent-window:`): **do not add them** to the arguments.

**Screen**

| Option | Effect |
|---|---|
| `/dynamic-resolution` | the VM changes resolution following the tab or window (default) |
| `/smart-sizing` | the VM keeps its resolution and the image is scaled to fit (less sharp text); alternative to `/dynamic-resolution` |
| `/scale-desktop:150` | enlarges Windows text and icons (100–500%), useful on high-resolution screens |
| `/scale:140` | remote screen scale factor (100, 140, 180) |
| `/bpp:32` | colour depth (16, 24, 32) |
| `+multimon` | uses all monitors (only with the console in a separate window) |
| `/monitors:0,1` | chooses which monitors to use with `+multimon` |
| `+span` | a single desktop spanning several monitors |

Full screen: in VM Station use `Ctrl+Alt+Enter`. `/f` is only fine with the
console in a separate window.

**PC resources inside the VM**

| Option | Effect |
|---|---|
| `+clipboard` | copy/paste between PC and VM (default) |
| `+home-drive` | your home appears in *This PC* in the VM |
| `/drive:data,/home/user/Documents` | shares a folder with the given name (`name,path`); can be repeated |
| `/sound` | VM audio on the PC speakers (default) |
| `/microphone` | PC microphone in the VM (Teams, calls) |
| `/printer` | PC printers available in the VM; `/printer:PrinterName` for just one |
| `/smartcard` | smart card / digital signature reader |
| `/usb:id:1234:5678` | passes a USB device (vendor:product from `lsusb`); needs permissions on the device |

**Performance and network**

| Option | Effect |
|---|---|
| `/network:lan` | maximum quality on a fast network (`auto`, `lan`, `broadband`, `modem`...) |
| `/gfx` | modern graphics (H.264/AVC), smoother with video and animations |
| `+auto-reconnect` | reconnects by itself if the network drops |
| `/timeout:30000` | longer wait on slow links (milliseconds) |
| `-compression` | disables compression (only on a very fast local network) |

**Security and session**

| Option | Effect |
|---|---|
| `/cert:ignore` | accepts the VM certificate without asking (default; fine on the internal VM network) |
| `/cert:tofu` | accepts the certificate the first time and warns if it changes |
| `+admin` | console/administrative session of Windows Server |
| `/gateway:g:gw.example.com,u:user,d:DOMAIN` | connection through a Remote Desktop Gateway |
| `/kbd:layout:0x410` | forces the Italian keyboard layout in the VM |
| `/log-level:DEBUG` | detailed log to understand an error (shown below the tab) |

Examples for *Extra arguments*, for options not available as a check box:

- a shared folder with a name: `/drive:projects,/home/user/Projects`
- a single printer: `/printer:PrinterName`
- through a Remote Desktop Gateway: `/gateway:g:gw.example.com,u:user,d:DOMAIN`

*"Unexpected keyword"* error below the tab: an argument xfreerdp does not
recognize, e.g. a path without `/drive:` in front, or a typo. The number after
*index* is the position of the wrong argument.

Configuration: `~/.config/vmstation/config.json` (mode 600), where only what
you change is saved. The defaults (Proxmox address, preferred VM network) come
from `/etc/vmstation/config.json`, generated by `modules/vmstation/default.nix`,
and follow the NixOS configuration.

To avoid typing the Proxmox password at every start, create an API token on
the server:

```bash
sudo pveum user token add localadmin@pam vmstation --privsep 0
```

and enter it for the server in *Home → Edit* (Token ID `vmstation` + secret).
`--privsep 0` matters: with *Privilege Separation* on, the token has no
permissions and the VM list stays empty. On an existing token:
`sudo pveum user token modify <user>@pam <token> --privsep 0`.

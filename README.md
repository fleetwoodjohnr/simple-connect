# Simple Connect

A secure SSH terminal, SFTP and remote desktop client for Linux, Windows and macOS. It is built on your system's
OpenSSH, with a modern interface and secure defaults.

![Terminal](docs/screenshots/terminal.png)

* **Terminal.** Full xterm.js terminal with tabs, multiple shells per connection,
  search, themes, font settings, full screen and a confirmation for multi-line pastes.
  Output stays smooth under floods thanks to flow control.
* **Files.** Two-pane SFTP browser over the *same* connection: drag and drop, folders,
  rename, copy, delete, permissions, a hidden-files toggle and filtering. Transfers are
  streamed, pipelined, resumable, pausable and verified with SHA-256. A built-in editor
  with syntax highlighting saves atomically.
* **Find devices.** Scan your local network for computers, servers and boards with SSH
  (name, IP, MAC, SSH version), then connect or save them in one click. Saved devices
  are recognised by MAC address even when their IP changes.
* **Connections.** Friendly names everywhere instead of IP addresses, folders,
  favorites, tags (`#tag` filtering), colors, search, quick connect (`user@host`,
  `ssh -p 2222 user@host`, `ssh://…`), your `~/.ssh/config` aliases, and jump hosts with
  a visual route.
* **sudo without retyping.** When `sudo` asks for your password, press Enter to send
  the password you signed in with. It is never shown, and never sent without your keypress.
* **Remote desktop.** See and control the desktop of Linux (X11, Wayland, headless),
  Windows and macOS computers over the same SSH connection: share the screen, open a
  virtual desktop that survives disconnects, or use Remote Desktop (RDP) and Screen
  Sharing. Fit or resize, full screen, clipboard, special keys, drop files to upload,
  and guided setup when nothing is installed. Nothing is exposed to the network. See
  [REMOTE_DESKTOP.md](REMOTE_DESKTOP.md).
* **Tunnels.** Local, remote and SOCKS forwarding, restored after reconnects.
* **Keys.** Generate Ed25519 / ECDSA / RSA or FIDO2 security-key SSH keys, import keys,
  copy or export public keys, and change passphrases.
* **Security first.** Host-key verification that can't be turned off, a prominent
  warning when a server's key changes, modern algorithms only, passwords in your system
  keyring or an Argon2id + XChaCha20-Poly1305 vault, app lock, clipboard auto-clear,
  redacted logs, and no telemetry or accounts.

| Trust a new server | Inspect a session | Errors you can act on |
|---|---|---|
| ![Host key](docs/screenshots/trust-host.png) | ![Security](docs/screenshots/connection-security.png) | ![Errors](docs/screenshots/friendly-errors.png) |

## Using Simple Connect

### Make your first connection

1. Press `Ctrl+K` (or click the search box at the top) and type `user@host`, or
   click **+** next to **Connections** to save one.
2. In the editor give it a **Name**, the **Host name or IP address**, **Port** and
   **User name**, and choose how to **Sign in with**: Automatic, Password, Key file or
   SSH agent. Folders, tags, color and icon are optional.
3. The first time you connect to a server you are shown its key fingerprint. Check it
   and approve it. If a known server's key later changes, the connection is blocked
   until you decide.

Don't know the address? Scan the local network from the Home page and connect to, or
save, a device from the results.

Under **Jump hosts → Connect through** you can list one or more
`user@host:port` servers, separated by commas, in the order they are reached.

Each open connection has its own tab with these views:

### Terminal

Open more shells with **+**, go full screen with the arrows at the right, and search
with `Ctrl+Shift+F`. Fonts, colour scheme, scrollback, copy-on-select and the
multi-line paste confirmation are in Settings. At a `sudo` prompt, press Enter to send
the password you signed in with.

### Files

This computer is on one side and the server on the other. Drag between the panes, or
from your desktop onto the server. The right-click menu has Open, Rename, Duplicate,
Permissions and Copy path. **Transfers** (bottom right) shows the queue, where you can
pause, resume and retry. Opening a text file edits it in the built-in editor.

### Remote Desktop

Choose how to open the desktop (share the current screen, a virtual desktop, RDP or
Screen Sharing, depending on the server). If the server has nothing installed,
**Set up…** guides you. The toolbar controls scaling, image quality, clipboard and
special keys. Details: [REMOTE_DESKTOP.md](REMOTE_DESKTOP.md).

![Remote desktop](docs/screenshots/remote-desktop.png)

![Choosing how to open the desktop](docs/screenshots/remote-desktop-options.png)

### Tunnels

**New tunnel** adds a **Local** forward, a **Remote** forward or a **SOCKS proxy**.
Tunnels are restored after a reconnect.

### Connection

Shows the server's key, the algorithms in use and the route taken.

### Keys, passwords and locking (Settings, `Ctrl+,`)

* **Keys:** generate Ed25519, ECDSA, RSA or FIDO2 keys, import keys, copy or export
  the public key, change a passphrase.
* **Saved passwords** go in your system keyring, or in an encrypted vault file with a
  master password.
* **App lock:** set a lock password, then lock after inactivity, on sleep, when the
  desktop session locks, or with **Lock now**.
* **Clipboard:** clear text copied from Simple Connect after a set time.
* **Export / Import:** back up your connections, optionally with saved passwords,
  encrypted with a backup password.

## Troubleshooting

- **The connection is blocked because the server's key changed.** Find out why (a reinstall, a new machine at
  the same address) before you accept the new key.
- **Sign-in fails.** Check the user name and the **Sign in with** choice; for a key file, check that the server
  has its public key.
- **Remote Desktop has nothing to connect to.** Use **Set up…**, or see [REMOTE_DESKTOP.md](REMOTE_DESKTOP.md).
- **A transfer stopped.** Resume or retry it from **Transfers**.

## How it works

Every connection is made by the system `ssh` (OpenSSH 8.5+). Simple Connect writes a
strict per-connection configuration, answers OpenSSH's prompts through a local
authenticated helper, and multiplexes the terminal, SFTP and tunnels over one
ControlMaster connection. It implements no cryptography of its own. See
[SSH_SECURITY.md](SSH_SECURITY.md).

## Install

Download the file for your computer from the [latest release](https://github.com/fleetwoodjohnr/simple-connect/releases/latest).
File names start with the system and processor (`linux-x86_64-…`, `windows-aarch64-…`);
`x86_64`/`x64`/`amd64` is most PCs and Intel Macs, `aarch64`/`arm64` is Apple Silicon and ARM PCs.

| System | File | How to install | Requirements |
|---|---|---|---|
| Windows | `…setup.exe` | Run it. SmartScreen may warn: **More info → Run anyway** | Windows 10 22H2+ or 11 (ARM64: 11). OpenSSH is included |
| macOS | `….dmg` | Drag Simple Connect to Applications, then allow it in **System Settings → Privacy & Security** | macOS 13+ |
| Ubuntu, Debian | `….deb` | `sudo apt install ./*Simple.Connect_*.deb` | Ubuntu 22.04+ / Debian 12+, `openssh-client` |
| Fedora and other RPM | `….rpm` | `sudo dnf install ./*Simple.Connect-*.rpm` | `openssh-clients` |
| Other Linux | `….AppImage` | `chmod +x` the file and run it | WebKitGTK 4.1, OpenSSH 8.5+ |

Or build it yourself ([BUILDING.md](BUILDING.md)).

Updates are checked at startup and daily. Settings → About lets you check manually,
disable automatic checks, or install a signed update after closing active work. macOS
builds use ad-hoc signatures and Windows builds may show unknown-publisher prompts;
see the release notes for installation instructions.

Works on GNOME, KDE Plasma, Cinnamon, XFCE, Hyprland and other desktops, on Wayland
and X11. Saved passwords use any Secret Service keyring (GNOME Keyring, KWallet); where
none exists, use the encrypted vault.

## Shortcuts

| | |
|---|---|
| `Ctrl+K` | Quick connect and command palette (`Ctrl+Shift+K` in a terminal) |
| `Ctrl+Shift+N` | New connection |
| `Ctrl+Shift+T` | New terminal in the current connection |
| `Ctrl+W` | Close tab (`Ctrl+Shift+W` in a terminal) |
| `Ctrl+Shift+F` | Search connections (find text when in a terminal) |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / paste in a terminal |
| `Ctrl+,` | Settings |
| `Ctrl+L` | Lock (`Ctrl+Shift+L` in a terminal) |

## Documentation

* [ARCHITECTURE.md](ARCHITECTURE.md): how the pieces fit together
* [THREAT_MODEL.md](THREAT_MODEL.md): threats, mitigations and residual risks
* [SECURITY.md](SECURITY.md): what is stored where, defaults, and reporting vulnerabilities
* [SSH_SECURITY.md](SSH_SECURITY.md): algorithm policy, host keys and authentication
* [REMOTE_DESKTOP.md](REMOTE_DESKTOP.md): remote desktop setup, security and limitations
* [DEVELOPMENT.md](DEVELOPMENT.md): setup, layout and tests
* [BUILDING.md](BUILDING.md): packaging and signed updates

## License

MIT OR Apache-2.0. The VNC viewer bundles [noVNC](https://github.com/novnc/noVNC)
(MPL-2.0); RDP uses [IronRDP](https://github.com/Devolutions/IronRDP) (MIT OR Apache-2.0).

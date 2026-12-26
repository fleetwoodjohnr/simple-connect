# Changelog

## 0.1.2

- Linux: the Open, Save and folder dialogs are now your desktop's own, so they follow the file
  manager you chose, such as Simple Files 0.2. They need `xdg-desktop-portal`, which nearly every
  desktop has; without it, `zenity` is used if installed.

## 0.1.1

- The README is now a full manual: installing, every view and setting, and shortcuts.
- Fixed: the updater uses the download names GitHub actually serves.
- Security: updated dependencies with published advisories, including the Remote Desktop (IronRDP) libraries.

## 0.1.0

- Installers for x64 and ARM64 Windows, macOS, and Linux.
- Bundled Windows OpenSSH client with authenticated local prompt transport.
- Native Windows Credential Manager and macOS Keychain storage, private application data, and desktop-lock handling.
- Automatic daily signed-update checks, opt-out, download progress, and safe installation after active work closes.
- Release workflows verify signed update files and complete platform coverage before publication.

See RELEASE_NOTES.md for prerequisites and operating-system signing limitations.

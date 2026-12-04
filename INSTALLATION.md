# NOËL — THE CHRISTMAS EDITION
## Installation Guide

Thank you for choosing NOËL!

NOËL is a Christmas-themed Firefox experience featuring a coordinated browser appearance and a custom New Tab experience.

---

## Before installation

1. Download and extract the NOËL package.
2. Make sure the `installers`, `chrome` and `Noel-new tab.xpi` files remain together in the extracted folder.
3. Close any unnecessary Firefox windows.
4. Run the installer for your operating system.

## Linux

1. Open the extracted NOËL folder.
2. Open a terminal in that folder.
3. Run:

   `chmod +x installers/linux/install-noel.sh`

4. Run:

   `./installers/linux/install-noel.sh`

5. Select your normal Firefox profile in the graphical selector.
6. Confirm installation.
7. Approve the NOËL extension installation in Firefox.
8. Completely restart Firefox.

The Linux installer supports standard Firefox profiles and detected Flatpak Firefox profiles.

## Windows

1. Extract the NOËL package.
2. Open the extracted folder.
3. Run `installers/windows/Install-NOEL.ps1` using PowerShell.
4. If needed, open PowerShell in the package folder and run:

   `powershell -NoProfile -ExecutionPolicy Bypass -File .\installers\windows\Install-NOEL.ps1`

5. Select your normal Firefox profile.
6. Confirm installation.
7. Approve the NOËL extension installation in Firefox.
8. Completely restart Firefox.

## macOS

1. Extract the NOËL package.
2. Open Terminal in the extracted folder.
3. Run:

   `chmod +x installers/mac/install-noel.command`

4. Run:

   `./installers/mac/install-noel.command`

5. Select your normal Firefox profile.
6. Confirm installation.
7. Approve the NOËL extension installation in Firefox.
8. Completely restart Firefox.

If macOS blocks the script, use Finder's right-click > Open option and follow the system prompts.

## Important: Restart Firefox

The browser appearance customization requires a complete Firefox restart.

If NOËL does not appear:
- Check that you selected the Firefox profile you normally use.
- Confirm that the NOËL extension is installed and enabled.
- Completely close and reopen Firefox.

## Backups

The installers back up existing files they replace before installation.

Backup locations:

- Linux: `~/.local/share/noel-backups/`
- Windows: `%LOCALAPPDATA%\NOEL\backups\`
- macOS: `~/Library/Application Support/NOEL/backups/`

Keep these backups until you are satisfied with the installation.

## Compatibility and support

NOËL is designed for Mozilla Firefox.

The installers modify Firefox profile customization files. They do not modify the signed extension package.

If you need help, contact the seller through the support channel provided with your purchase.

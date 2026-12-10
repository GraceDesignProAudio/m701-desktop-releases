# m701 Desktop

Finds and controls Grace Design m701 units on your network: preamps, converters, cue mixers, routing, meters,
monitor control and the m108s connected to them, with presets, snapshots, MIDI and OSC.

## Download

Get the newest version from **[Releases › Latest](../../releases/latest)** (betas are under all
[Releases](../../releases)):

- **macOS 13 or later** (Apple Silicon and Intel): `m701-Desktop-<version>-mac.dmg`. Open it and drag
  **m701 Desktop** to Applications. (The `-mac.zip` is the same app, for the app's own updates.)
- **Windows 10/11:** `m701-Desktop-Setup-<version>.exe`, a signed installer, for every user of the computer.
- **Linux (x64):** `m701-desktop-<version>-x86_64.AppImage` (`chmod +x`, then run it) or
  `m701-desktop-<version>-amd64.deb` (`sudo apt install ./m701-desktop-<version>-amd64.deb`).

From 0.9.0-beta.2 on, the app checks for newer versions by itself and offers to update with one click
(**App update** at the foot of its sidebar, or Help › Check for Updates…). Betas are offered only to
people already running a beta.

## For Grace Design: publishing a version

`latest.json` describes the newest version for each platform; installed apps read it at
`https://raw.githubusercontent.com/GraceDesignProAudio/m701-desktop-releases/main/latest.json`.
The app files are attached to the releases, never committed (see `.gitignore`).

1. Set the version in electron-m701's `package.json`, then build and sign on each computer (its README,
   "Package").
2. Write the release notes as `notes/<version>.md` here (one per version, kept with the releases). On each
   computer, write that platform's entry into `latest.json`, in the electron-m701 folder:
   `node scripts/release-manifest.mjs --releases ../m701-desktop-releases --notes ../m701-desktop-releases/notes/<version>.md`
   It keeps the other platforms' entries and prints the `gh` commands for the next two steps.
3. Make the release `v<version>` here (mark betas as pre-releases), with the files **without renaming
   them**: the `.zip` and `.dmg` (macOS), the Setup `.exe` (Windows), the `.AppImage` and `.deb` (Linux).
   The second computer adds its files to the same release.
4. Then commit and push `latest.json`. Installed apps offer the update within a day.

Publish the files before pushing `latest.json`, so the download links work the moment apps see them. A
platform is offered the update only once its own entry has the new version. An app installs an update only
if its size and SHA-256 match `latest.json` and it carries the same code signature as the app already
installed (macOS: Developer ID team and notarization; Windows: the Authenticode signer). The AppImage isn't
signed: its checksum is all that's checked.

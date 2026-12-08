<p align="center">
  <img src="assets/logo.svg" alt="OmniX" width="96" />
</p>

<h1 align="center">OmniX</h1>

<p align="center">
  <b>One console-style app for every emulator on your PC.</b><br />
  Install and update emulators, sort your games, fetch art, set up controllers and back up your saves,
  from the NES to the Nintendo Switch 2.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-0.4.0-7C5CFF" />
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D4" />
  <img alt="Built with" src="https://img.shields.io/badge/built%20with-Rust%20%C2%B7%20Tauri%202%20%C2%B7%20Svelte%205-E8A33D" />
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0--or--later-2FA84F" />
</p>

---

## Why OmniX

Playing your own games on a PC usually means a dozen emulators, each with its own downloads, updates, folders,
controller mapping and save location. OmniX takes care of all of it and gives you one place to pick a game and play,
with a mouse, a keyboard or just a controller from the couch.

- **Emulators, handled.** One click installs the right build from the official source. OmniX keeps each one portable,
  checks for updates, and lets you roll back or remove a version.
- **Your games, sorted.** Drop files into your downloads folder. OmniX recognises the console from the file's
  contents, moves the game into the right folder, and groups multi-file games, updates and DLC.
- **A library that looks like one.** Box art and hero images from SteamGridDB, saved next to each game so they load
  instantly and travel with your library.
- **Press A to play.** Games open full screen in the right emulator, already set to your controller and picture
  settings. To leave a game, hold **View + Menu** for two seconds.
- **Saves you can trust.** Saves are backed up before and after every game and before every emulator update. Restore
  any backup in one click, export everything as a zip, or keep a copy in OneDrive or Google Drive.
- **Clear answers, not error codes.** The Health page checks BIOS files, firmware and keys before you play, and tells
  you in plain words what is missing or out of date.

## Supported systems

| Maker | Systems | Emulator |
|---|---|---|
| Nintendo | NES · SNES | ares |
| | Game Boy · Game Boy Color · Game Boy Advance | mGBA |
| | Nintendo 64 | RMG |
| | GameCube · Wii | Dolphin |
| | Wii U | Cemu |
| | Nintendo DS | melonDS |
| | Nintendo 3DS | Azahar |
| | Nintendo Switch | Ryubing |
| | Nintendo Switch 2 *(experimental)* | Lichii |
| Sony | PlayStation | DuckStation |
| | PlayStation 2 | PCSX2 |
| | PlayStation 3 | RPCS3 |
| | PlayStation 4 *(experimental)* | shadPS4 |
| | PlayStation Portable | PPSSPP |
| | PlayStation Vita | Vita3K |
| Microsoft | Xbox | xemu |
| | Xbox 360 | Xenia Canary |
| Sega | Master System · Mega Drive / Genesis · Game Gear | ares |
| | Dreamcast | Flycast |
| NEC | PC Engine / TurboGrafx-16 | ares |

You can pick a different emulator for any system or game. To add an emulator or use another source, see
[Customising the catalog](#customising-the-catalog).

## Getting started

1. Download `OmniX_<version>_x64-setup.exe` from the latest release and run it. No administrator rights are needed.
2. The setup wizard asks where to keep your library, which consoles you play, which emulators to install, and for any
   BIOS or keys those consoles need. You can skip any step and come back to it later in Settings.
3. Add games with **＋ Add game** or drop them into a watched folder. They appear on the shelf, ready to play.

OmniX checks for its own updates at startup and installs them only when you say so.

### Requirements

- Windows 10 or 11, 64-bit
- Microsoft Edge WebView2 Runtime (included with Windows 11)
- An Xbox-compatible controller is recommended but not required

## Your games, your files

OmniX is a launcher and a manager. It **never downloads games, BIOS, firmware or keys**. You supply these from
hardware and software you own:

| Console | What you need |
|---|---|
| PlayStation / PlayStation 2 | A BIOS dumped from your console |
| PlayStation 3 | The official `PS3UPDAT.PUP` system update |
| PlayStation Vita | The official `PSVUPDAT.PUP` system update |
| Xbox | BIOS, MCPX boot ROM and HDD image from your console |
| Switch / Switch 2 | `prod.keys` and firmware dumped from your own console |

OmniX reads key and firmware versions only to tell you whether they are recent enough for a game. Key values are never
logged, displayed or sent anywhere.

## Where OmniX keeps things

| What | Where |
|---|---|
| Settings, database and logs | `%APPDATA%\OmniX` (or `data\` next to `omnix.exe` when a `portable.txt` file is present) |
| Library | `%USERPROFILE%\OmniX` by default, configurable in Settings |
| Games | `<library>\roms\<system>`, with art alongside each game |
| Emulators | `<library>\emulators\<emulator>\<version>`, each in portable mode |
| BIOS, firmware and keys | `<library>\bios` |
| Save backups | `<library>\saves\<emulator>`, plus an optional copy in a folder you choose |

Uninstalling an emulator from OmniX never removes your save backups.

## Building from source

**Prerequisites:** Rust (stable, MSVC toolchain), Node.js 20 or later, and the WebView2 Runtime.

```powershell
npm install                 # once
npm run tauri dev           # run the app with hot reload
npm run dev                 # UI only, in a browser at http://localhost:1420, with a mocked backend
npm run tauri build         # release build and NSIS installer in target\release\bundle\nsis
```

### Quality checks

```powershell
cargo test --workspace
cargo clippy --workspace --all-targets
npm run check
```

Live checks against every emulator's real download source (needs network access):

```powershell
cargo test -p omnix-emulators --test live -- --ignored --nocapture
```

### Releasing

`scripts/release.ps1` builds a signed installer and the `latest.json` update feed for a GitHub release. Its header
explains how to set up the signing key once. Keep the private key and its password out of the repository.

## Architecture

OmniX is a Rust workspace with a Tauri 2 shell and a Svelte 5 interface.

| Path | Responsibility |
|---|---|
| `manifests/` | System and emulator catalog (TOML), compiled into the app |
| `crates/omnix-core` | Catalog model and validation, settings, folder layout, launch commands |
| `crates/omnix-db` | SQLite schema, migrations and queries |
| `crates/omnix-emulators` | Release sources (GitHub, Forgejo, JSON feeds), resumable downloads, safe archive extraction, versions, emulator configuration, health checks, save backups |
| `crates/omnix-roms` | Game identification by extension and file header, DAT matching |
| `crates/omnix-app` | Tauri commands, game launching, art, folder watching, controller handling |
| `ui/` | Svelte 5 frontend, built for both controller and mouse |
| `docs/DESIGN.md` | Product design, numbered decision log and roadmap |

### Customising the catalog

To add an emulator or point one at a different source, put an `emulators.toml` in the config folder
(`%APPDATA%\OmniX`). An entry with the same `id` as a built-in one replaces it. The header of
[`manifests/emulators.toml`](manifests/emulators.toml) documents every field. OmniX validates the catalog at startup
and reports any problem in the app.

## Roadmap

Released: emulator management, game import and identification, art, the first-run wizard, picture and controller
setup, self-update, Switch key checks, retro systems, and save backups with a cloud-folder copy (0.4).

Planned: a Linux build, IGDB metadata, RetroAchievements, arcade (MAME / FBNeo) and Sega Saturn. See
[docs/DESIGN.md](docs/DESIGN.md#8-roadmap) for details.

## License

OmniX is licensed under the [GNU General Public License v3.0 or later](https://www.gnu.org/licenses/gpl-3.0.html).
Each emulator is a separate project under its own license, and OmniX downloads it from that project's official
source. All product names and trademarks belong to their respective owners. OmniX is not affiliated with or endorsed
by Nintendo, Sony, Microsoft, Sega or NEC.

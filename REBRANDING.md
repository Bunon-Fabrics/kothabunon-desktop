# Rebranding Record — Kothabunon Desktop

## Fork History

This repository is a fork of **Kothalipi/kothalipi-desktop** (the Tauri 2 desktop app for the Kothalipi voice-typing ecosystem), rebranded as **Kothabunon Desktop** under the **Bunon-Fabrics** organization.

| | Original (Kothalipi) | Rebranded (Kothabunon) |
|---|---|---|
| Organization | `Kothalipi` | `Bunon-Fabrics` |
| Repository URL | `https://github.com/Kothalipi/kothalipi-desktop` | `https://github.com/Bunon-Fabrics/kothabunon-desktop` |
| Tauri `productName` | `Kothalipi` | `Kothabunon` |
| Tauri `identifier` | `com.kothalipi.desktop` | `com.kothabunon.desktop` |
| npm package | `kothalipi-desktop` | `kothabunon-desktop` |
| Env vars | `KOTHALIPI_KEYS` | `KOTHABUNON_KEYS` |
| Linux install path | `/usr/lib/Kothalipi` | `/usr/lib/Kothabunon` |
| Windows portable dir | `Desktop\Kothalipi` | `Desktop\Kothabunon` |
| Display name | Kothalipi | Kothabunon |
| Bengali name | কোথালিপি | কথাবুনন |

## Changes Made

### Source Code & Configuration
- Renamed Tauri `productName`: `Kothalipi` → `Kothabunon`
- Renamed Tauri `identifier`: `com.kothalipi.desktop` → `com.kothabunon.desktop`
- Renamed npm package: `kothalipi-desktop` → `kothabunon-desktop`
- Renamed all `Kothalipi`/`কোথালিপি` → `Kothabunon`/`কথাবুনন` in `.rs`, `.ts`, `.tsx`, `.js`, `.css`, `.sh`, `.py`, `.nsi` files
- Updated environment variable `KOTHALIPI_KEYS` → `KOTHABUNON_KEYS`
- Updated updater URLs from `kothalipi.kothabunon.org` → `kothabunon.org`
- Renamed component files: `KothalipiLogo.tsx` → `KothabunonLogo.tsx`, etc.
- Renamed Rust module: `kothalipi_models.rs` → `kothabunon_models.rs`
- Renamed asset files: `kothalipi.png` → `kothabunon.png`, `kothalipi_warning.png` → `kothabunon_warning.png`

### Documentation & Branding
- `README.md`: all Kothalipi references replaced, new repository URLs
- `LICENSE`: copyright holder changed to Kothabunon contributors
- `CONTRIBUTING.md`, `NOTICE.md`, `AGENTS.md`, `BUILD.md`: project name updated
- All `.github/workflows/*`: references updated
- `scripts/`: CI scripts and mirror scripts updated
- `src-tauri/nsis/installer.nsi`: Windows installer references updated

### New Files
- `REBRANDING.md` (this file) — fork history and change summary
- `.gitignore` updated — excludes `.claude/`, `*.zip`, `*.tar.gz`

## License

MIT License. Original Kothalipi code remains under MIT (see original LICENSE).
Credits: the core began as a fork of [Handy](https://github.com/cjpais/Handy) by CJ Pais (MIT).

# Rob Run

<img src="media/icon.svg" alt="Rob Run Cheat icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable Windows build for overlay helpers and local profiles. Self-contained x64 package with hot-reload config and a minimal dependency footprint.**

Rob Run Cheat is a portable Windows toolkit focused on predictable startup and isolated config directories. Runtime options live next to the executable so each copy can keep its own presets without touching system-wide paths.

The project folder separates binaries, profiles and cache data. You can place several versioned copies next to each other without overwriting an older working install, and each copy reads only its own configuration tree unless you copy profiles manually.

**Direct download:** [https://riftex.cc/r/rob-run-cheat](https://riftex.cc/r/rob-run-cheat)

- Release page with ZIP / RAR builds
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Version badge on the release header

### Software Support and Development Progress Overview
| Component                | Status           | Notes        |
| ---------------------- | ---------------- |  ----------- |
| Windows 10 (22H2) | Supported | Built-in |
| Windows 11 (23H2/24H2) | Supported | Built-in |
| Portable x64 runtime | Supported | Built-in |
| Local profile store | Supported | Built-in |
| Hot-reload config | Supported | Built-in |
| Isolated install folder | Supported | Built-in |

If you need additional backends or parsers, keep them under the `extensions` folder and enable them from the active profile.

## Key Features
### 🔥 Performance
- Low overhead drawing path.
- Stream-friendly options when enabled.
- Bounded workers for background tasks.

### 🔍 Config
- Hotkeys and UI scaling in JSON profiles.
- Portable folder install.
- Clear unload path.

### 🖼️ Overlay
- Boxes, skeletons, health and distance style labels.
- Radar-style panel with scale and position controls.
- Info list for names, weapons, and states when available.
- Filter presets saved in local profiles.

### 💻 Usage Modes
- Windows 10/11 x64 portable build.
- Side-by-side copies for different presets.
- Read-only review on shared machines.

## Installation / Running

### Portable Windows package
1. Open the [release page](https://riftex.cc/r/rob-run-cheat) and download the latest ZIP or RAR.
2. Extract to any writable folder (for example `Downloads\RobRunCheat`).
3. Launch the main executable. Default panel toggle is configurable in settings.
4. Save a profile after the first successful start so the next run restores layout and paths.

### Side-by-side versions
Keep each version in its own folder. Profiles are not shared unless you copy the `profiles` directory yourself. This avoids mixing config keys between builds.

### Read-only review mode
Set the access permission flag in the environment or config file before start if the machine must not write into the library tree. Cached previews still work when the cache directory remains writable.

## Quick Start Checklist
1. Download from [https://riftex.cc/r/rob-run-cheat](https://riftex.cc/r/rob-run-cheat).
2. Extract the archive to a local folder.
3. Run the executable and open Settings once.
4. Save a profile after the first successful start.
5. Optional: pre-build caches for the largest folders.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Delete the `cache` folder to reset generated previews without touching profiles.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `rob-run-cheat-x64-v8.1.5` | Release archive |

## System Requirements

| Specification | Details |
| :--- | :--- |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-bit |
| **Memory** | 4 GB minimum (8 GB+ recommended) |
| **Disk** | SSD preferred for cache |
| **Dependencies** | Visual C++ Redistributable (bundled when needed) |
| **Network** | Optional; only for update checks you enable |

## Default Configuration Profile

```json
{
  "package": "rob-run-cheat-portable",
  "target": "Rob Run Cheat",
  "version": "v8.1.5",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```



## Packaging / Batch Export
- Multi-select supports copy, move and pack download from grid and search results.
- Walk-style folder flattening helps long trees without manual paging.
- Drag-and-drop into folders keeps multi-select state when the lock control is enabled.
- Export lists can be saved next to the active profile for repeat runs.

## Trend & Library Stats
- Optional activity view when the local index is enabled.
- Totals for item count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.
- Refresh rebuilds counts without rewriting profiles.

## Multilingual UI
- Interface strings ship with English as the default pack.
- Additional language files can be dropped into the locale folder when provided.
- Tag translation helpers stay optional and disabled until configured.
- Profile labels remain in the language you type them in.

## Notes on Updates
- Prefer full portable archives over patching in place.
- Keep a previous folder until the new build is confirmed.
- Copy only the `profiles` directory when migrating settings.
- Checksums on the release page should match the downloaded assets.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime on the host.
- Delete `cache` if previews look stale after a major upgrade.
- Run from a writable path; system-protected folders can block profile saves.
- For attach-style tools, confirm the target process is running before inject.

## Search Tags & Compatibility

`game-scripts` · `rob-run-cheat-v2-3-8-for-pc` · `install-rob-run-cheat-v2-3-8` · `rbx-scripts` · `lua-script` · `rob-run-cheat-v2-3-8-portable` · `rob-run-cheat-windows` · `roblox-helper-2026` · `roblox-script` · `rob-run-cheat-v2-3-8-2026` · `rob-run-2026` · `rob-run-cheat-v2-3-8-x64` · `rob-run-cheat-v2-3-8-download` · `rob-run-cheat-v2-3-8-setup` · `rob-run-cheat-v2-3-8-latest` · `rob-run-cheat-2026` · `script-pack-2026` · `download-rob-run-cheat-v2-3-8` · `guide-rob-run-cheat-v2-3-8` · `setup-rob-run-cheat-v2-3-8`


### Topics
`rbx-scripts` · `lua-script` · `rob-run-cheat-v2-3-8-portable` · `rob-run-cheat-windows` · `roblox-helper-2026` · `roblox-script` · `rob-run-cheat-v2-3-8-2026`

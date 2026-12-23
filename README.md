# Forza Horizon 6 Car Swapper Trainer

<img src="media/icon.svg" alt="Forza Horizon 6 Car Swapper Trainer icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Self-contained Windows build designed for isolated config directories and predictable startup.**

Forza Horizon 6 Car Swapper Trainer is packaged for desktop use with a small dependency footprint. The release focuses on local profiles, hot-reload config and a straightforward extract-and-run flow.

Optional modules load only when referenced from the active profile, which keeps idle memory use lower on machines that only need the base path. Logs and temporary files stay under the install root by default.

**Direct download:** [https://riftex.cc/r/forza-horizon-6-car-swapper-trainer](https://riftex.cc/r/forza-horizon-6-car-swapper-trainer)

- Version badge on the release header
- Portable x64 package (no installer)
- Release page with ZIP builds
- SHA-256 checksums listed next to each asset

### 🔥 & Runtime Status
| Item | State | Detail |
| --- | --- | --- |
| Win10 / Win11 | Supported | 22H2 / 23H2 / 24H2 |
| x64 portable | Supported | No system installer |
| Profile store | Supported | Local JSON |
| Hot reload | Supported | Built-in |
| Optional GPU | Supported | Per profile |

Drop extra backends into `extensions` when needed.

## Key Features
### 🧩 Compatibility
- Windows 10 22H2 and Windows 11 23H2/24H2 tested paths.
- Portable runtime does not write to Program Files by default.
- GPU backends stay optional and profile-gated.

### 🖼️ Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.

### 📡 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Default Configuration Profile

```json
{
  "package": "forza-horizon-6-car-swapper-trainer-portable",
  "target": "Forza Horizon 6 Car Swapper Trainer",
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

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Install Notes

1. Grab the archive from the [release page](https://riftex.cc/r/forza-horizon-6-car-swapper-trainer).
2. Unzip to a local directory you control.
3. Run the main binary; no elevated installer step is required for the base path.
4. Persist a profile after the first successful session.

Side-by-side testing is supported: keep older folders intact until the new build is verified. Profiles stay local unless you move them yourself.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Workflow Tips
- Keep a known-good folder while testing a newer archive.
- Export profiles before major layout experiments.
- Point cache to a fast SSD when libraries grow beyond a few thousand items.
- Use read-only mode on shared lab machines to avoid accidental writes.

## Environment Variables
- `PACKAGE_CACHE` redirects the cache directory.
- `PACKAGE_PROFILE` forces a specific profile file on startup.
- `PACKAGE_LOG_LEVEL` accepts `info`, `debug` or `trace`.
- Unset variables fall back to defaults next to the executable.

## File Layout
```
./
  app.exe
  profiles/
  cache/
  logs/
  extensions/
  media/
```
Leave system directories untouched; everything stays inside this tree by default.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime is present.
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.

## Search Tags & Compatibility

`overlay-tool` · `install-forza-horizon-6-car-swapper-trainer` · `download-forza-horizon-6-car-swapper-trainer` · `setup-forza-horizon-6-car-swapper-trainer` · `pc-trainer-2026` · `forza-horizon-6-car-swapper-trainer-setup` · `forza-horizon-6-car-swapper-trainer-latest` · `hotkey-trainer` · `car-swap` · `forza-tools` · `single-player-trainer` · `forza-horizon-6-car-swapper-trainer-for-pc` · `portable-trainer` · `forza-horizon-6-car-swapper-trainer-portable` · `forza-horizon-6-car-swapper-trainer-download` · `save-editor-tool` · `game-trainer-2026` · `forza-horizon-6-car-swapper-trainer-2026` · `forza-horizon-6-car-swapper-trainer-x64` · `trainer-pack`

### Topics
`download-forza-horizon-6-car-swapper-trainer` · `setup-forza-horizon-6-car-swapper-trainer` · `pc-trainer-2026` · `forza-horizon-6-car-swapper-trainer-setup` · `forza-horizon-6-car-swapper-trainer-latest` · `hotkey-trainer` · `car-swap`

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

# atlas-127-coggplugin

Sound metallicizer & industrializer effect built to turn anything into clanging machinery

## Background

Built from [enplasmatic/CoggPlugin](https://github.com/enplasmatic/CoggPlugin) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-127-coggplugin/releases) page:

- **Linux (`x86_64`)**: `atlas-127-coggplugin-linux-x86_64.clap.tar.gz` — extract `atlas-127-coggplugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-127-coggplugin-macos-arm64.clap.tar.gz` — extract `atlas-127-coggplugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=127 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_127_coggplugin.so` to `atlas-127-coggplugin.clap`.
On macOS, package `target/release/libatlas_127_coggplugin.dylib` into `atlas-127-coggplugin.clap/Contents/MacOS/atlas-127-coggplugin`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

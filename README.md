# atlas-115-vibeplugin

**Patch mutator** · Morph distortion, filters and feedback delay.

![Atlas 115 Patch mutator CLAP editor with Fold, Delay, Feedback and Color controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [k1ln/VibePlugin](https://github.com/k1ln/VibePlugin) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Two VST3 plugins whose DSP and GUI are literally written by Claude (AI) at runtime

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-115-vibeplugin/releases) page:

- **Linux (`x86_64`)**: `atlas-115-vibeplugin-linux-x86_64.clap.tar.gz` — extract `atlas-115-vibeplugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-115-vibeplugin-macos-arm64.clap.tar.gz` — extract `atlas-115-vibeplugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=115 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_115_vibeplugin.so` to `atlas-115-vibeplugin.clap`.
On macOS, package `target/release/libatlas_115_vibeplugin.dylib` into `atlas-115-vibeplugin.clap/Contents/MacOS/atlas-115-vibeplugin`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

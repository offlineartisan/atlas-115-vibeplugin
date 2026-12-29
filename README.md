# atlas-115-vibeplugin

**Patch mutator** · Morph distortion, filters and feedback delay.

![Atlas 115 Patch mutator Factory Control CLAP editor with Fold, Delay, Feedback and Color controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [k1ln/VibePlugin](https://github.com/k1ln/VibePlugin) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Factory Control UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Two VST3 plugins whose DSP and GUI are literally written by Claude (AI) at runtime

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-115-vibeplugin/releases) page:

- **Linux (`x86_64`)**: `atlas-115-vibeplugin-linux-x86_64.clap.tar.gz` — extract `atlas-115-vibeplugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-115-vibeplugin-macos-arm64.clap.tar.gz` — extract `atlas-115-vibeplugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Factory Control** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

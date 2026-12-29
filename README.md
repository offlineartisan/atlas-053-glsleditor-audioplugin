# atlas-053-glsleditor-audioplugin

**Signal raster** · Fold a stereo signal along a drawn scan curve.

![Atlas 053 Signal raster CLAP editor with Fold, Scan, Palette and Contrast controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [COx2/glslEditor_AudioPlugin](https://github.com/COx2/glslEditor_AudioPlugin) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Live-coding GLSL fragment shader editor inside a DAW slot

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-053-glsleditor-audioplugin/releases) page:

- **Linux (`x86_64`)**: `atlas-053-glsleditor-audioplugin-linux-x86_64.clap.tar.gz` — extract `atlas-053-glsleditor-audioplugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-053-glsleditor-audioplugin-macos-arm64.clap.tar.gz` — extract `atlas-053-glsleditor-audioplugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=53 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_053_glsleditor_audioplugin.so` to `atlas-053-glsleditor-audioplugin.clap`.
On macOS, package `target/release/libatlas_053_glsleditor_audioplugin.dylib` into `atlas-053-glsleditor-audioplugin.clap/Contents/MacOS/atlas-053-glsleditor-audioplugin`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

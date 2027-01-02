# Hi, I'm x-R0b0T-x 👋

**I build free & open-source desktop tools: fast, portable, and private by design.**

Rust, Tauri & C++ developer focused on audio, video, and everyday utilities. Everything I ship runs locally on your machine: no installers, no telemetry, no background services. Extract, run, and get things done.

## Projects

### 🎛️ [Audio ToolZ](https://github.com/x-R0b0T-x/Audio-ToolZ) · [Download](https://github.com/x-R0b0T-x/Audio-ToolZ/releases/latest)

<img src="https://raw.githubusercontent.com/x-R0b0T-x/Audio-ToolZ/main/prez/v2/02-main-interface.webp" width="700" alt="Audio ToolZ portable audio workstation">

A complete portable audio workstation in a single ~12 MB executable (v2.1).
- Editing, sampling, mastering, vocal processing & restoration
- 18 built-in DSP effects + Z-Mastering modular console with LUFS / True Peak metering
- Built-in Z-Tag, Z-Splitter (`.cue`), Z-Ripper (CD), 3 themes (Studio Dark, Foundry, Matrix) & 10 languages

`Windows · Rust · Tauri v2 · React · TypeScript · WebAssembly · GPL-3.0`

### 🔄 [Z-Converter](https://github.com/x-R0b0T-x/Z-Converter) · [Download](https://github.com/x-R0b0T-x/Z-Converter/releases/latest)

<img src="https://raw.githubusercontent.com/x-R0b0T-x/Z-Converter/main/assets/screenshots/01-main-converter.png" width="700" alt="Z-Converter audio format converter">

Fast, clean portable audio converter with zero DSP bloat. Companion to Z-Tag.
- 24 input formats -> 9 output formats (FLAC, WAV, MP3, M4A, ALAC, AIFF, OGG, Opus, WavPack)
- Tags & cover art preserved, high-precision resampling, multi-core batch conversion
- Embedded FFmpeg, safe atomic overwrites, Explorer right-click & `Shift + Right-Click` express mode (EN / FR)

`Windows · Rust · Tauri v2 · FFmpeg · GPL-3.0`

### 🎬 [Z-Player](https://github.com/x-R0b0T-x/Z-Player) · [Download](https://github.com/x-R0b0T-x/Z-Player/releases/latest)

<img src="https://raw.githubusercontent.com/x-R0b0T-x/Z-Player/main/assets/screenshots/02-playback-rife.png" width="700" alt="Z-Player 60/90/120 FPS GPU media player">

Ultra-light portable Windows x64 media player (**v2.0**, ~11.3 MB) with real-time GPU frame interpolation.
- Native 60 / 90 / 120+ FPS playback via RIFE v4.6 neural AI (Direct3D 11) and adaptive MEMC, plus adaptive 1440p/4K/8K cache
- Zero black bars, 60+ formats, CUE sheets, seamless 2.5 s audio crossfade, 10-band EQ, 7 accent themes & Mini-card compact mode
- Universal multi-site page analyzer & downloader (YouTube MP4 H.265 + SponsorBlock, interactive WebView2 preview), live Internet radio & audio visualizer (EN / FR)

`Windows · C++ · Direct3D 11 · RIFE v4.6 · FFmpeg · yt-dlp · MIT`

### 📰 [Z-RSS](https://github.com/x-R0b0T-x/Z-RSS) · [Download](https://github.com/x-R0b0T-x/Z-RSS/releases/latest)

<img src="https://raw.githubusercontent.com/x-R0b0T-x/x-R0b0T-x/main/assets/z-rss-v1.2.png" width="700" alt="Z-RSS v1.2 Nord Slate RSS reader">

Lightweight portable RSS & Atom reader for Windows and Linux (v1.2, Nord Slate UI).
- Bilingual interface (English by default, built-in French support) with full keyboard navigation
- Automatic OPML sync & scheduled backups, fast favicons, clean Readability article extraction
- Fork of [SnapRSS](https://github.com/masterrite/SnapRSS), thanks to [@masterrite](https://github.com/masterrite) 🙏

`Windows · Linux · Rust · Tauri v2 · Apache-2.0`

### 🏷️ [Z-Tag](https://github.com/x-R0b0T-x/Z-Tag) · [Download](https://github.com/x-R0b0T-x/Z-Tag/releases/latest)

<img src="https://raw.githubusercontent.com/x-R0b0T-x/Z-Tag/main/assets/screenshots/01-main-editor.png" width="700" alt="Z-Tag multi-file tag editor">

Portable audio tag, cover art & batch rename editor, one right-click away in Explorer.
- 24 audio formats, 825-genre instant autocomplete, smart batch file renamer
- Fullscreen multi-source cover search (Local, Apple Music, Deezer, MusicBrainz) + offline PNG optimizer
- Native Windows 11/10 Explorer context menu & InfoTip tooltips (EN / FR)

`Windows · Rust · Tauri v2 · GPL-3.0`

## Principles

- **Portable first**: one folder, any drive, zero installation
- **Local & private**: your files stay on your machine, no telemetry
- **Performance matters**: lightweight binaries, native GPU & DSP performance, no Electron
- **Useful over complex**: features that earn their place

## Stack

Rust · Tauri v2 · C++ · Direct3D 11 · TypeScript · React · WebAssembly · FFmpeg

---

⭐ If one of these tools saves you time, a star helps others find it.
💬 Audio ToolZ community: [Telegram](https://t.me/Audio_ToolZ)

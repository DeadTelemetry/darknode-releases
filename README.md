# DarkNode

Private, on-device AI chat for Android by **Dead Telemetry Technologies**.

This repository hosts **public signed APK releases, changelogs, and SHA-256 checksums** for DarkNode (formerly Off-grid AI).

---

## Downloads & Updates

- **All releases & changelogs:** https://github.com/DeadTelemetry/darknode-releases/releases
- **Latest release (`v0.43.0-beta`):** https://github.com/DeadTelemetry/darknode-releases/releases/tag/v0.43.0-beta
- **Direct APK download (`v0.43.0-beta`):** https://github.com/DeadTelemetry/darknode-releases/releases/download/v0.43.0-beta/DarkNode-0.43.0-beta.apk

Inside the app, tap **Settings › About & updates › Check for updates** anytime to check this feed for newer versions.

---

## Key Features

- **100% On-Device AI (`llama.cpp`):** Bundled `i8mm` CPU and **Vulkan GPU** backends (Adreno, Mali, Xclipse, Tensor) with an exact custom GPU layer slider, Flash Attention, thermal step-down protection, direct split-model URL downloads, multi-LoRA stacking (up to 6 adapters), and GGML RPC split-across-devices support.
- **Offline Speech & Audio Transcription:** Bundled `whisper.cpp` for live offline voice chat / Car mode and transcribing attached `.wav`, `.mp3`, `.m4a`, `.ogg`, `.opus`, `.flac`, `.aac`, and `.webm` voice memos in chunks.
- **Private Library:** Searchable on-device Library indexing for **PDF, EPUB, Word, PowerPoint, Excel, zip, notes, and code**.
- **Privacy & Security First:**
  - **Ghost chat (RAM only)** with screenshot protection that never touches storage, backups, memory, or widgets.
  - Hardware-backed **AES-256-GCM** encrypted vault, **Cryptographic Shred** panic wipe (with Quick Settings tile), and optional **Duress PIN**.
  - **Hard Off-Grid Lock** native kill switch blocking all non-loopback network traffic, plus a RAM-only **Network Audit Log**.
  - Optional encrypted **AES-256-GCM** weekly folder backups.
- **PC Cluster & Turbo Mode:** Connect your own Ollama, LM Studio, or `llama-server` machines over local Wi-Fi, Tailscale, or HTTPS tunnels, plus `rpc-server` workers to split a single large model across devices.
- **Dead Telemetry Suite:** True-black **Dead Telemetry Noir** AMOLED theme and pairing with **Dead DNS** (Local VPN Firewall & Custom DNS).

---

## Verifying Your Download (SHA-256)

Every release ships with an APK-only `SHA256SUMS.txt`.

1. **In the app (easiest):** Open **Settings › About & updates › Check for updates**, tap **Verify APK**, and select the downloaded `.apk` file.
2. **Command line:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
   Or on Windows PowerShell:
   ```powershell
   Get-FileHash .\DarkNode-*.apk -Algorithm SHA256
   ```

---

## Requirements

- Android 8.0+ (`arm64-v8a` device recommended for the fast native engine and Vulkan GPU backend)
- Model files (`.gguf`), LoRA adapters (`.gguf`), and Whisper models are downloaded separately when you choose them and keep their own licenses.

---

## Privacy & Contact

DarkNode includes **no ads, no analytics, and no telemetry**. Your chats and documents stay on your phone.

Questions, feedback, or bug reports: **DeadTelemetry@gmail.com**

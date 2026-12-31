# Off-grid AI

Private, on-device AI chat for Android by **Dead Telemetry Technologies**.

This repository hosts **public signed APK releases, changelogs, and SHA-256 checksums** for Off-grid AI.

---

## Downloads & Updates

- **All releases & changelogs:** https://github.com/DeadTelemetry/off-grid-ai-releases/releases
- **Latest release (`v0.38.8-beta`):** https://github.com/DeadTelemetry/off-grid-ai-releases/releases/tag/v0.38.8-beta
- **Direct APK download (`v0.38.8-beta`):** https://github.com/DeadTelemetry/off-grid-ai-releases/releases/download/v0.38.8-beta/Off-grid-AI-0.38.8-beta.apk

Inside the app, tap **Settings › About & updates › Check for updates** anytime to check this feed for newer versions.

---

## Key Features

- **100% On-Device AI (`llama.cpp`):** Bundled `i8mm` CPU and **Vulkan GPU** backends (Adreno, Mali, Xclipse, Tensor) with partial GPU layer offload, Flash Attention, thermal step-down protection, and side-by-side GPU vs. CPU benchmarking.
- **Offline Speech & Audio Transcription:** Bundled `whisper.cpp` for live offline voice chat / Car mode and transcribing attached `.wav`, `.mp3`, `.m4a`, `.ogg`, `.opus`, `.flac`, `.aac`, and `.webm` voice memos in chunks.
- **Offline Wikipedia & Private Library:** Built-in Kiwix offline Wikipedia support plus searchable Library indexing for **PDF, EPUB, Word, PowerPoint, Excel, zip, notes, and code**.
- **Privacy & Security First:**
  - **Ghost chat (RAM only)** that never touches storage, backups, memory, or widgets.
  - Hardware-backed **AES-256-GCM** encrypted vault, **Cryptographic Shred** panic wipe (with Quick Settings tile), and optional **Duress PIN**.
  - **Hard Off-Grid Lock** native kill switch blocking all non-loopback network traffic.
  - Optional encrypted **AES-256-GCM** weekly folder backups and phone-to-phone QR/PIN offline sharing.
- **Optional PC Turbo Mode:** Connect your own Ollama, LM Studio, or `llama-server` machine over local Wi-Fi or Tailscale.
- **Dead Telemetry Suite:** Pairs cleanly with **Dead DNS** (Local VPN Firewall & Custom DNS).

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
   Get-FileHash .\Off-grid-AI-*.apk -Algorithm SHA256
   ```

---

## Requirements

- Android 8.0+ (arm64-v8a device recommended for the fast native engine and Vulkan GPU backend)
- Model files (`.gguf`), Whisper models, Piper voices, and Wikipedia packs (`.zim`) are downloaded separately when you choose them and keep their own licenses.

---

## Privacy & Contact

Off-grid AI includes **no ads, no analytics, and no telemetry**. Your chats and documents stay on your phone.

Questions, feedback, or bug reports: **DeadTelemetry@gmail.com**

# Tape Looper

**An 8-track tape-style live looper for macOS.**

Full project details, screenshots, and licensing are available at **[tapelooper.com](https://tapelooper.com)** (mirror: [tapelooper.netlify.app](https://tapelooper.netlify.app/)).

> *Note: This public repository hosts releases and downloads for Tape Looper. The application source code is private.*

---

## Download

**[Download Tape Looper 1.5.0 (.dmg)](https://github.com/koostix/tape-looper/releases/latest/download/TapeLooper.dmg)**

- **Version:** 1.5.0 (build 22)
- **Platform:** macOS 14.0+ (Universal — Apple Silicon & Intel)
- **Size:** ~2.8 MB
- **Trial:** Full 14-day unrestricted demo (no account required)

## Key Features

- **8 Synced Tracks:** Mono or stereo-linked pairs with per-track `×2` / `÷2` loop lengths, musical-ratio speed, reverse, and 5 ms declicked Mute / Solo / ON-OFF.
- **LOOP & TAPE Modes:** Cycle loops on the grid or flip any strip to linear `TAPE` for vocals and solos that walk the song.
- **Song Mode (v1.5.0):** Build Sections (`MAIN`, `VERSE`, `CHORUS`, …) with bar-quantized switching, sequence them into a **Song Chain**, and **Bounce** a 24-bit stereo mix plus bar-1-aligned per-track stems offline.
- **C++20 Real-Time DSP Engine:** Block-processed mix, varispeed, Delay, Reverb, SSL-style Bus Compressor, and zero-latency brick-wall Limiter.
- **Neural Amp Modeler + Tuner on INPUT:** Print `.nam` amp models directly to tape with built-in 3-band tone stack and clean-DI chromatic tuner (free amp captures at [TONE3000](https://www.tone3000.com/)).
- **24-Bit WAV Sessions & Mixdowns:** Automatic session saving, mix-to-disk recording, and auto-fade.

## Installation

1. Open `TapeLooper.dmg` and drag **TapeLooper.app** into **Applications**.
2. On first launch, macOS may show an unverified-developer notice — click **Done**, then open **System Settings → Privacy & Security → Security** and click **Open Anyway**.
3. If needed via Terminal:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/TapeLooper.app"
   ```

## Trial & Licensing

Tape Looper includes a complete **14-day free trial**. To unlock permanently, purchase a license at **[tapelooper.com](https://tapelooper.com)** (or directly via [Lemon Squeezy](https://tapelooper.lemonsqueezy.com/checkout/buy/acae9723-dc34-4706-8963-ae347bb23033)) and activate your key inside the app.

- One license covers up to **3 Macs**.
- One-time online activation via Lemon Squeezy; runs fully offline afterward.

## Verification

- **SHA-256 (`TapeLooper-1.5.0.dmg`):**
  ```
  eeb3118e416147cc364e8cf08191e5d4ebabe3abaa9b2adf3bf5bf3cfb70069b
  ```

---

© 2026 Macroform Music · [tapelooper.com](https://tapelooper.com) · [hello@tapelooper.com](mailto:hello@tapelooper.com)

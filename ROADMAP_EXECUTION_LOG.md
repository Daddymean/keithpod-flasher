# Roadmap Execution Log — Cross-Project Roadmap (Dec 29, 2026)

- **Repository:** `Daddymean/keithpod-flasher`
- **Branch:** `roadmap/cross-project-dec29`
- **Base `origin/main` SHA:** `96ffae29d97112923b37213748d6c36a5e43e402`
- **Initialized (UTC):** `2026-12-29T20:38:25Z`

## Pre-Settled Architectural Decisions & Guardrails

1. **Decision 1 — Watch Radio Boundary:** Keep `Alterego/firmware/watch-esp32s3` BLE-only by default (preserving LE SC single-bond + NVS scope-hold guards in `ble_gatt_server.c` and `firmware/watch-esp32s3/README.md`). Gate Wi-Fi/IP features (`openai-live-esp32` WebRTC peer, `slate` HTTP/WS direct push) behind explicit Kconfig flags defaulting to `=n`, and feed `slate` declarative JSON cards over the existing encrypted BLE downlink (`7b6a0003`) as the default watch transport.
2. **Decision 2 — License Boundary:** Strict OSI MIT / Apache-2.0 / BSD-3-Clause only. Do not copy `bellbird/app/` (PolyForm Noncommercial 1.0.0), do not link `espressif/esp_audio_codec` (Espressif Modified MIT field-of-use restriction), skip `Sylkron/wifi_wx.c` (Open-Meteo CC BY 4.0), and verify font licenses (SIL OFL 1.1) before copying any font files.
3. **Decision 3 — Alterego TTS Mode:** Keep offline local TTS as the default zero-cloud voice output engine in `TtsManager.kt` (no automatic cloud Gemini TTS calls in offline/default mode); keep Android `TextToSpeech` fallback behind a clean interface until `.bbpack` Ming 3.0 weights are staged on device.
4. **Decision 4 — VM vs. Windows-Host Scope:** Execute everything buildable/verifiable in this Linux VM (Gradle builds/unit tests, `gcc` host tests, Linux LVGL sim, pinned ESP-IDF `v5.5.2` builds + `idf.py size-components`, Python/Rust CLI hooks, and ARTEMIS script authoring). Do not fake physical Pixel 10 Pro ADB runs, physical Waveshare bench flashing, or local Windows/ZFS Sovereign Soul (`pdfctx`) runs — emit ready-to-run scripts and a Windows verification checklist below.

### Hard Guardrails
- Zero commits, pushes, or force-pushes to `main`/`master`.
- One roadmap item per atomic commit with provenance (`THIRD_PARTY_NOTICES.md` / `NOTICE` + commit message URL, SHA, license).
- One engine per role (one on-device ASR = Parakeet LiteRT NPU; one local TTS = Bellbird Ming 3.0 NPU / system fallback; one SQLite memory engine; one LVGL 9 stack).
- No autonomous prompt self-rewriting on Gemini Nano or unattended agent skill self-installation.

## Wave 0 — Workspace, Toolchain & Baseline Verification

### Mounted Repositories
| Repository | Local Path | Status | Branch | Base `origin/main` SHA |
| --- | --- | --- | --- | --- |
| `Daddymean/Alterego` | `/home/antigravity/Daddymean/Alterego` | mounted, writable | `roadmap/cross-project-dec29` | `a154a853a9b30ae538c3fb77e0ec22b787400a97` |
| `Daddymean/Agentickeyboard` | `/home/antigravity/Daddymean/Agentickeyboard` | mounted, writable | `roadmap/cross-project-dec29` | `9a5056fb5517d21227cf03635083866f69a5800d` |
| `Daddymean/keithpod-flasher` | `/home/antigravity/Daddymean/keithpod-flasher` | mounted, writable | `roadmap/cross-project-dec29` | `96ffae29d97112923b37213748d6c36a5e43e402` |
| `Daddymean/Nexus-Bridge` | `/home/antigravity/Daddymean/Nexus-Bridge` | mounted, writable | `roadmap/cross-project-dec29` | `59d11caa884d68f45c32c3c3ca30da6e8b847e63` |

*(Also mounted in workspace, untouched: `Daddymean/Agentickeyboard-lab`, `Daddymean/cross-platform-llm-client`.)*

### Toolchain Audit (Linux VM)
- **Installed & verified:** JDK `21.0.13.0.3`, Android SDK (`/opt/android-sdk`: `platforms;android-34`, `35`, `36`, `36.1`, `37.2`; `build-tools;33.0.2`, `34.0.0`, `35.0.0`, `36.0.0`, `37.0.0`; `platform-tools` `37.0.1`), GCC `13.3.0`, CMake, Ninja, `ccache`, Python `3.12.16`, `uv`, `pytest`, Rust `1.100.0` (`x86_64-unknown-linux-gnu`), Node 22, `gh` (`Daddymean`), `libpng-dev`, ~85 GB free disk.
- **Network reachability verified (HTTP 200):** GitHub, Google Maven (`litert:2.4.2`, `litert-npu-runtime-google-tensor:2.4.2`, `litertlm-android:0.19.1`), Maven Central, Gradle distributions, `index.crates.io`, `static.rust-lang.org`, PyPI, Espressif downloads & component registry (`https://components.espressif.com/`). *(Note: `https://crates.io` root returned 403, `index.crates.io/config.json` returned 200.)*
- **Deferred prerequisites (install before later waves):**
  - **Before Wave 2 (`Alterego` Bellbird Rust/C++ NPU):** Android NDK (`ndk;27.2.12479018`) + Rust `aarch64-linux-android` target (`rustup target add aarch64-linux-android`).
  - **Before Wave 3 (`Alterego` ESP32-S3 Watch):** Pinned ESP-IDF `v5.5.2` (commit `30aaf64524299d3bde422ca9a2848090d1bc5d0f`, matching `.github/workflows/watch-hold-verification.yml`) + `esp32s3` toolchain, and `libsdl2-dev` for Linux LVGL desktop/CI simulator (`tools/watch-hud-sim` and `beecord` virtual sim).
- **Non-blocking notes:** `kotlinc` not on `PATH` (optional Kotlin cross-check skipped by `Alterego`'s `run_host_tests.sh` unless `REQUIRE_KOTLIN=1`); Slack `#agent-board` plugin not connected in this VM; `pio` absent (not required for pure ESP-IDF `v5.5.2` or static `keithpod-flasher` checks).

### Baseline Verification (`Daddymean/keithpod-flasher`)

| UTC Timestamp | Command | Exit Code | Result Summary |
| --- | --- | --- | --- |
| `2026-12-29T20:38:25Z` | `sha256sum -c SHA256SUMS` | `0` | `keithpod-waveshare_amoled206-factory.bin: OK` |
| `2026-12-29T20:38:25Z` | `python3 -m json.tool manifest.json >/dev/null && echo "manifest.json valid JSON"` | `0` | `manifest.json valid JSON` |
| `2026-12-29T20:38:25Z` | `grep -q 'manifest.json' index.html && ls -lh keithpod-waveshare_amoled206-factory.bin` | `0` | `index.html` references `manifest.json`; binary size `1.4M` (`1372640` bytes) |

## Wave 3 — Watch Firmware Alignment Check (`Daddymean/Alterego` Wave 3)

- **Binary Status:** `keithpod-waveshare_amoled206-factory.bin` was **not** modified or replaced; existing WebSerial flasher artifact remains verified and intact.
- **Alterego Wave 3 Commits (`roadmap/cross-project-dec29`):**
  - `42de26ea1c271b88910461368bcdae9572224b2c` + `d3a8e2ca547c3b146db739cd492576081ff9cb39` — Sylkron encrypted Gadgetbridge BLE + AMOLED dim-clock power FSM
  - `1bcb3212c6c8893ef6939f2538bc1324ddd3f0ee` — beecord 2.06 audio/Opus (`esphome/micro-opus`, Apache-2.0) + encrypted BuzzLink + Linux virtual sim
  - `9aab802770d1429add7d26d3d2c9c735c8364401` — Kconfig-gated `live_peer` WebRTC/Opus (`CONFIG_COMPANION_WEBRTC_LIVE_PEER=n`)
  - `2f2c867ee8ffdf2349ffd298781c939197b56f0e` — Slate declarative JSON-to-LVGL cards over encrypted BLE `0xC2` (`CONFIG_COMPANION_SLATE_WIFI_DIRECT=n`)
- **Default Watch Build Posture:** Pinned ESP-IDF `v5.5.2` (`30aaf64524299d3bde422ca9a2848090d1bc5d0f`), BLE-only by default, `companion_watch.bin` = `0x87d50` bytes (`556368` B, `47%` free of `0x100000`), bootloader `0x5240` bytes (`36%` free), zero `espressif/esp_audio_codec`.
- **HOLD Notice:** Physical flashing of Wave 3 candidates onto Waveshare ESP32-S3-Touch-AMOLED-2.06 hardware remains on **HOLD** pending explicit approval from Keith and NVS backup verification. Do not overwrite `keithpod-waveshare_amoled206-factory.bin` until bench sign-off completes.

| UTC Timestamp | Command | Exit Code | Result Summary |
| --- | --- | --- | --- |
| `2026-12-30T03:26:29Z` | `sha256sum -c SHA256SUMS && python3 -m json.tool manifest.json >/dev/null && ls -lh keithpod-waveshare_amoled206-factory.bin` | `0` | `keithpod-waveshare_amoled206-factory.bin: OK`; `manifest.json valid JSON`; `1.4M` intact |

## Windows-Host Verification Checklist (Decision 4)

- [ ] Physical Pixel 10 Pro ADB / ARTEMIS live smoke runs.
- [ ] Local Windows/ZFS Sovereign Soul (`pdfctx`) verification.
- [ ] Physical Waveshare ESP32-S3-Touch-AMOLED-2.06 web-flasher / bench checks (**HOLD — do not flash hardware without Keith's explicit approval**).

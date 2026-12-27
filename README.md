<p align="center">
  <img src="assets/icon.jpg" alt="RawCam App Icon" width="160" />
</p>

<h1 align="center">RawCam</h1>

<p align="center">
  <strong>Zero-ISP Pro Cinema Video &amp; RAW DNG Capture for Android</strong><br/>
  Natural color · Unprocessed sensor output · 100% Offline &amp; Zero-GPS Privacy
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%2011%2B%20(API%2030%2B)-10B981?style=flat-square" alt="Android 11+" />
  <img src="https://img.shields.io/badge/Language-Kotlin%20%2B%20GLSL-F59E0B?style=flat-square" alt="Kotlin + GLSL" />
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-38BDF8?style=flat-square" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline%20%C2%B7%20Zero%20Internet-10B981?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Status-v1.1.0%20Active%20Development-E53935?style=flat-square" alt="v1.1.0" />
</p>

> **Note:** This public repository showcases the concept, architecture, build milestones, technology stack, and custom branding of **RawCam**. The full application source code is maintained in a separate private repository.

---

## The Idea

Modern smartphone cameras aggressively over-process images and video by default — stacking artificial edge sharpening halos, heavy AI smoothing, synthetic HDR tone mapping, and boosted saturation.

**RawCam** is a pure-capture Android camera application designed to give creators direct access to their phone's camera sensor for **natural, unprocessed cinema footage and true RAW photography**:

- **Zero Artificial Processing:** Explicitly disables ISP edge sharpening (`EDGE_MODE_OFF`), vendor beauty/HDR scene modes, and digital EIS crop/warping, with controllable Noise Reduction (`OFF` / `MINIMAL`).
- **Video-First High-Bitrate Capture:** Direct `Camera2 → MediaCodec → MediaMuxer` recording in **Natural Rec.709**, **Flat / Log** custom tone curves, and **10-bit HLG (BT.2020)** on supported Android 13+ devices, up to 200 Mbps with 48 kHz / 320 kbps stereo AAC audio and external USB/Bluetooth mic routing.
- **True RAW Still Mode (`.dng`):** Full `RAW_SENSOR` Bayer capture written via `DngCreator` straight to `DCIM/RawCam`.
- **Two-Stage Hardware Verification Gate:** Automatically probes each device's Camera2 capabilities and hardware codecs on first run, safely tests real stream combinations, caches a verified device profile, and transparently unlocks or gates features with exact reasons.
- **Ultra-Safe & 100% Offline by Design:** Hard-strips `INTERNET`, Wi-Fi/network state, GPS location, and broad legacy storage permissions at build time (`tools:node="remove"` + automated Gradle manifest check). Saves exclusively via Scoped MediaStore with active Thermal and Low-Storage Auto-Protect guards.

---

## How It Was Built (Strategic Steps)

1. **Step 1 — Project Foundation & Security Lock**
   - Set up Android 11+ (`minSdk 30`, `targetSdk 35`, `compileSdk 36`) with minimal offline-only dependencies and automated manifest-merge verification guaranteeing zero network, location, or broad-storage permissions.
2. **Step 2 — Two-Stage Capability & Calibration Engine**
   - **Stage 1 (Static Probe):** Inspects lenses, hardware levels (`LEVEL_3` / `FULL` / `LIMITED`), manual ISO/shutter/focus ranges, ISP bypass modes, and hardware HEVC/AVC encoders.
   - **Stage 2 (Active Self-Test):** Safely tests real Camera2 capture sessions (including 10-bit HLG & `RAW_SENSOR`) in isolated `try/catch` blocks, caches the verified profile per OS build fingerprint, and powers the **Device Capability Report**.
3. **Step 3 — Crash-Safe Camera2 Manual Engine**
   - Built a mutex-serialized Camera2 session state machine with strict resource teardown, custom logarithmic Flat/Log tone curves, Zero-ISP request configuration, and Hybrid Auto-to-Manual controls (ISO, Shutter Speed / 180° Shutter Angle, White Balance Kelvin + Tint, Manual Focus, EV, AE/AF Lock).
4. **Step 4 — Direct Video, Audio, DNG & Safety Pipelines**
   - Built direct surface-input `MediaCodec` + `MediaMuxer` recording (keeping the encoded video untouched by preview shaders), 48 kHz stereo 320 kbps AAC capture with live L/R dB meters and silent fallback, `DngCreator` RAW photo capture, optional JSON technical sidecar logging, and Thermal / `<500 MB` Storage / Lifecycle Auto-Protect finalization.
5. **Step 5 — OpenGL ES 3.0 Cinema Monitoring Viewfinder**
   - Implemented real-time GPU shaders for **2-texel Zero-ISP Focus Peaking**, animated **45° Overexposure Zebras (70–99 IRE)**, preview-only **Rec.709 LUT Assist**, and a throttled **live RGB + Luma Histogram** FBO pass — leaving the Camera2 recording surface 100% clean.
6. **Step 6 — Adaptive Dark OLED Cinema HUD, Branding & Real-Device Testing**
   - Designed an adaptive Portrait & Landscape cinema HUD (auto-locking orientation during recording), bundled the **Tapestry** brand display font offline, crafted custom adaptive/round metallic icons, and verified on real Android hardware with `ffprobe` & DNG binary audits.

---

## Languages, APIs & Tech Stack

| Layer | Technologies Used |
|---|---|
| **Primary Language** | **Kotlin** (2.3) |
| **GPU Shaders** | **GLSL** (OpenGL ES 3.0 / ESSL 3.00 with ESSL 1.00 fallback) |
| **UI & Design System** | **Jetpack Compose**, **Material 3**, custom Dark OLED Cinema theme, bundled **Tapestry** font |
| **Camera & Media Pipeline** | **Android Camera2 API**, **MediaCodec**, **MediaMuxer**, **DngCreator**, **AudioRecord**, **Scoped MediaStore** |
| **Hardware Safety & Sensors** | **PowerManager Thermal API**, **StatFs Storage Watchdog**, **SensorManager** (Horizon Level) |
| **Concurrency & Serialization** | **Kotlin Coroutines & StateFlow**, **kotlinx.serialization (JSON)** |
| **Build & Verification** | **Gradle Kotlin DSL**, **Android Gradle Plugin 9**, **JUnit 4**, custom manifest security audit task |

---

## App Icon

<p align="center">
  <img src="assets/icon.jpg" alt="RawCam Square Icon" width="180" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/icon_round.png" alt="RawCam Round Icon" width="180" />
</p>

---

## Roadmap (Next Up — v1.2)

- Full multi-camera physical lens discovery (hidden `physicalCameraIds` + `CONTROL_ZOOM_RATIO` optical lens switching)
- High-speed `60fps` stream capability probing across Qualcomm & MediaTek HALs
- Separate SDR vs HDR hardware encoder routing & explicit `DataSpace` color tagging
- Refined manual exposure metering (live EV stop meter + ISO/Shutter coupling transparency)
- Adaptive `NR MINIMAL` / `NR OFF` presets tuned for high-MP Quad-Bayer sensors

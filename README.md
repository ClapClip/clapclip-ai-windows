# ClapClip AI for Windows — Local GPU Face Swap, Video Enhancer & Whisper Transcription

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(64--bit)-0078D4)](https://www.clapclip.net/download)
[![GPU](https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD%20%7C%20Intel%20(DirectML)-76B900)](https://www.clapclip.net/download)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Inference-success)](https://www.clapclip.net/blog/what-runs-locally-in-clapclip-ai)

**ClapClip AI** is a native Windows 10/11 desktop app that runs **AI video & photo face swap, live webcam face swap, AI video super-resolution, and offline Whisper transcription** directly on your own graphics card (**NVIDIA GeForce/RTX, AMD Radeon, and Intel Arc/Iris** via DirectML) — with **zero Python setup, zero CUDA version conflicts, and zero cloud uploads**.

- **Direct Windows Installer (Official CDN):** [https://www.clapclip.net/download](https://www.clapclip.net/download)
- **Instant Redirect Link:** [https://www.clapclip.net/get-clapclip](https://www.clapclip.net/get-clapclip)
- **GitHub Releases:** [Releases](https://github.com/ClapClip/clapclip-ai-windows/releases)
- **Quick Browser Trial (Photos & GIFs):** [https://faceswap.free](https://faceswap.free)

---

## Why Desktop Creators Switch from FaceFusion / Roop / Cloud Tools to ClapClip AI

| Capability | ClapClip AI (Windows) | FaceFusion / Roop (CLI/WebUI) | Cloud Web Face Swappers |
| :--- | :--- | :--- | :--- |
| **Installation** | **1-click native Windows installer** | Manual Python, Git, FFmpeg & 10+ GB CUDA/ONNX setup | Browser-only |
| **GPU Support** | **NVIDIA, AMD Radeon & Intel Arc (DirectML)** | Primarily NVIDIA CUDA (AMD/DirectML often breaks) | Cloud GPU queue |
| **Preview Speed** | **Real-time side-by-side preview before export** | Render-then-check | Pay credits per render |
| **Video Length Limit** | **Unlimited** (bound only by local disk space) | Unlimited | Usually capped at 15–60s or expensive per-minute credits |
| **Privacy** | **100% offline media processing** (files never leave PC) | Local | Private footage uploaded to third-party servers |
| **Live Webcam Swap** | **Built-in GPU Dual/Mirror view + ID mapping** | Separate DeepFaceLive setup required | Rare / high latency |

---

## Core Local Tools Included in One App

1. **Video & Photo Face Swap**
   - **4 AI fusion models** with real-time side-by-side preview, edge blur, fusion area, and portrait face restoration.
   - **Multi-face scene mapping**: assign distinct replacement faces to multiple people in the same clip.
   - **Batch folder processing** & **no clip-length cap** for HD and 4K footage.
2. **Live Webcam Face Swap**
   - Real-time GPU webcam stream with Dual & Mirror views, face detection presets, and multi-ID mapping for streaming and virtual cameras ([guide](https://www.clapclip.net/blog/live-face-swap-controls-in-clapclip)).
3. **AI Video & Image Enhancer ([enhance.place](https://enhance.place))**
   - **3 video modes**: *Adaptive*, *I-frame acceleration* (enhances anchor frames and reconstructs inter-frames from motion), and *Per-frame quality*.
   - **5 models**: Standard (2×), General (4×), Fast, Deblur, and Animation (2D/anime), plus Natural/Stronger portrait passes.
4. **Offline Whisper Transcription ([clapclip.net/transcript](https://clapclip.net/transcript))**
   - Built on `whisper.cpp` with 3 local models (Fast, Balanced, Accurate), 40+ languages, TXT/SRT/VTT/DOCX export, unlimited duration, completely free.
5. **AI Shorts Generator, Format Converter (FFmpeg), Background Cutout & Video Downloader (`yt-dlp`)**

---

## Reproducible Engineering Benchmarks

Every measurement we publish states the test machine, input degradation, and scoring script at [clapclip.net/benchmarks](https://clapclip.net/benchmarks):

- **Pixel Containment Check ([study](https://www.clapclip.net/blog/face-swap-containment-check))**: Comparing swapped output against a no-op SDK control at 512×512 and 256×256 showed **100% of changed pixels (>8/255 RGB delta) stayed inside the face region**, with a mean absolute difference outside the face region of **0.0007 / 255** (background, hair, and clothing untouched).
- **2× Super-Resolution vs OpenCV `INTER_LANCZOS4` ([study](https://www.clapclip.net/blog/2x-image-upscaling-ai-vs-lanczos))**: Measured higher full-frame RGB PSNR (**27.331 vs 27.240 dB**; **27.088 vs 26.506 dB**) and SSIM (**0.8546 vs 0.8301**; **0.7622 vs 0.7333**) on degraded Q50 JPEG reference images.

---

## System Requirements & Pricing Disclosure

- **OS**: Windows 10 (version 1809+) or Windows 11, 64-bit
- **RAM**: 8 GB minimum (16 GB+ recommended for long 1080p/4K videos)
- **GPU**: DirectX 12 / DirectML compatible GPU (NVIDIA GeForce GTX 1060+ / RTX series, AMD Radeon RX series, or Intel Arc / Iris Xe)
- **Pricing**: Free to download; transcription, format conversion, background cutout, and real-time face-swap / video-enhancement previews are free. Exporting face-swapped or AI-enhanced videos is an in-app purchase (subscription or one-time lifetime license, exported with **no watermark**).

## Companion Browser Utilities by ClapClip

- **[FaceSwap.free](https://faceswap.free)** — Online photo & unwatermarked animated GIF face swap
- **[Enhance.place](https://enhance.place)** — Free 2× / 4× online photo upscaler (no login) & print-size DPI calculator
- **[Cutout.free](https://cutout.free)** — Free 4096 px transparent PNG background remover & passport photo size reference
- **[ClapClip.art](https://clapclip.art)** — Online single-link public video & MP3 downloader

Support & bug reports: [support@clapclip.net](mailto:support@clapclip.net)

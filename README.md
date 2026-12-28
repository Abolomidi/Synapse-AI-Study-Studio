<div align="center">
  <img src="assets/synapse-logo.png" alt="Synapse Logo" width="108" height="108" />
  <h1>Synapse</h1>
  <p><strong>Offline-First AI Study, Research &amp; Presentation Desktop Studio</strong></p>
  <p><em>Engineered by Abolfazl Omidi</em></p>

  <p>
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
    <img src="https://img.shields.io/badge/macOS-Universal%20(Apple%20Silicon%20%2B%20Intel)-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS Universal" />
    <img src="https://img.shields.io/badge/Linux-AppImage%20%2F%20DEB-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  </p>
  <p>
    <img src="https://img.shields.io/badge/Tauri%20v2-Rust-24C8DB?style=flat-square&logo=tauri&logoColor=white" alt="Tauri v2" />
    <img src="https://img.shields.io/badge/React%2019-TypeScript-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/Vault-AES--256--GCM%20%2B%20PBKDF2--210K-10B981?style=flat-square" alt="AES-256-GCM" />
    <img src="https://img.shields.io/badge/License-Proprietary-8B5CF6?style=flat-square" alt="Proprietary License" />
  </p>

  <p>
    <a href="https://github.com/Abolomidi/Synapse-AI-Study-Studio/releases/latest"><strong>Download Latest Release</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="#visual-tour">Visual Tour</a>
    &nbsp;&middot;&nbsp;
    <a href="#core-capabilities">Features</a>
    &nbsp;&middot;&nbsp;
    <a href="#architecture--security">Architecture &amp; Security</a>
  </p>
</div>

---

## Overview

**Synapse** is a cross-platform, offline-first desktop studio built for students, researchers, and instructors. It unifies native multi-format document reading, live fullscreen slide presentation tools, multi-model AI tutoring, hands-free bilingual voice control, local computer-vision hand gestures, procedural ambient soundscapes with active noise isolation, and active-recall exam preparation inside one lightweight Rust/Tauri native shell.

> **Distribution Notice:** Synapse is proprietary closed-source software. This repository distributes **official compiled desktop installers only** via [GitHub Releases](https://github.com/Abolomidi/Synapse-AI-Study-Studio/releases/latest).

---

## Download Installers

Grab the latest verified binary for your operating system from the **[Releases Page](https://github.com/Abolomidi/Synapse-AI-Study-Studio/releases/latest)**:

| Operating System | Package Format | Architecture | Notes |
| :--- | :--- | :--- | :--- |
| **Windows** | `.exe` (NSIS Setup) / `.msi` | x64 (Windows 10 & 11) | Includes English & Farsi installer UI |
| **macOS** | `.dmg` (Universal) | Apple Silicon (M1–M4) & Intel | macOS 11 Big Sur or newer |
| **Linux** | `.AppImage` / `.deb` | x86_64 | Ubuntu, Debian, Fedora, Arch, Mint |
| **Checksums** | `SHA256SUMS.txt` | All platforms | Verify file integrity before install |

<details>
<summary><strong>Quick Installation Notes (Windows / macOS / Linux)</strong></summary>

- **Windows:** Run the `.exe` installer. If Windows SmartScreen displays a prompt for an independent publisher, click **More info → Run anyway**.
- **macOS:** Open the `.dmg` and drag **Synapse** into **Applications**. On first launch, if macOS Gatekeeper asks to confirm an independent build, right-click the app → **Open** (or allow it in *System Settings → Privacy & Security*).
- **Linux (`.AppImage`):**
  ```bash
  chmod +x Synapse_*.AppImage
  ./Synapse_*.AppImage
  ```
- **Linux (`.deb` on Ubuntu / Debian):**
  ```bash
  sudo apt install ./Synapse_*_amd64.deb
  ```

</details>

---

## Visual Tour

### Glassmorphic Entry & Encrypted Account Vault
<p align="center">
  <img src="assets/01-welcome.png" alt="Synapse Welcome Screen" width="100%" />
</p>

### Unified Research Dashboard & Multi-Model AI Copilot
<p align="center">
  <img src="assets/02-dashboard.png" alt="Synapse Dashboard" width="100%" />
</p>

### Document & Fullscreen Presentation Studio
<p align="center">
  <img src="assets/03-document-studio.png" alt="Synapse Document Studio" width="100%" />
</p>

### Procedural Soundscapes & Active Noise Isolation Studio
<p align="center">
  <img src="assets/04-sound-anc-studio.png" alt="Synapse Sound and ANC Studio" width="100%" />
</p>

### Themes, Offline Backup & Developer Settings
<p align="center">
  <img src="assets/05-settings.png" alt="Synapse Settings and Themes" width="100%" />
</p>

---

## Core Capabilities

### Document & Live Presentation Studio
- **Multi-Format Reader & Split View:** Inspect up to 4 documents side-by-side (`PDF`, `PPTX`, `DOCX`, `XLSX`, `CSV`, `Markdown`, code, images, and editable study notes).
- **True Fullscreen Presenter Mode:** Compact floating presenter dock with Pen, Highlighter, Geometric Shapes, Text overlays, Laser Pointer, Spotlight, Blackout Curtain (`B`), Slide Grid (`G`), Timer, and full **Lecture Video + Audio Recording**.
- **Instant Whiteboard / Blackboard Overlay:** Drop a live whiteboard or chalkboard directly over any PowerPoint slide, annotate live, save snapshots, or dismiss seamlessly back to the slide.
- **1-Click Slides to Flashcards:** Convert any slide or PDF page directly into Leitner Spaced Repetition flashcards.

### Multi-Model AI Hub & Citations
- **Unified Provider Gateway:** Bring your own API keys for **Google Gemini**, **OpenRouter**, **Groq**, **OpenAI**, **Anthropic Claude**, **DeepSeek**, **Qwen**, or run 100% offline models locally via **Ollama** / **LM Studio**.
- **Role-Based Model Routing:** Assign dedicated models for Chat, Deep Reasoning, and Vision tasks.
- **Region Snip-to-AI & Page Citations:** Crop any diagram, formula, or chart directly from a PDF and send it to the AI Tutor with clickable page-number citations.

### Hands-Free Bilingual Voice Assistant
- **Always-Auto Persian & English:** Speak commands naturally in English, Persian, or mixed back-to-back without toggling modes.
- **Deep Full-App Control:** Open any module or sub-tab, trigger multi-step commands (*"open search and type neural networks"*, *"open calculator and calculate 25 * 4"*), manage soundscapes, switch themes, or dismiss hands-free.

### Offline Camera Hand Gesture Control
- **Local 21-Point Landmark Engine:** Powered by an embedded offline **MediaPipe HandLandmarker WASM** pipeline — video frames never leave your device.
- **Zero-Conflict Ergonomics:** Distinct one-shot gestures for Zoom In (`Fist`), Zoom Out (`Open Palm`), and Page Swipe (`Index Finger`) accessible from any screen.

### Soundscapes & Active Noise Isolation Studio
- **22 Synthesized Multi-Layer Soundscapes:** Real-time Web Audio API procedural sound synthesis (rain, thunder, fireplace, ocean, forest, lo-fi tones, binaural focus textures) with mixable channels, warmth control, custom mix presets, and sleep timers.
- **Active Acoustic Isolation:** AirPods-inspired ambient masking profiles plus optional local-only microphone-adaptive noise compensation and persistent custom audio uploads stored in IndexedDB.

### Active Recall, Math Notes & Study Utilities
- **Exam Lab & Leitner SRS:** Timed exam simulator, Mistake Notebook, Image Occlusion, and clickable Leitner flashcards with fresh hidden-answer review.
- **Infinite Whiteboard & Handwritten Math Notes:** Freehand canvas with an iPadOS-inspired `4 + 4 =` handwritten math solver (offline glyph + recursive-descent parser with optional Vision fallback).
- **Floating Power Tools:** Global Command Palette (`Ctrl+K`), Floating Scientific Calculator & Unit Converter (`Ctrl+Shift+C`), Quick Scratchpad (`Alt+N`), and Native Embedded Study Browser.

---

## Architecture & Security

Synapse is engineered with a **local-first, zero-telemetry security architecture**:

- **Password Hardening:** Local vault credentials use **PBKDF2-SHA256 (210,000 iterations)** with random 128-bit salts, constant-time digest comparison, strong password rules, and automated brute-force lockout protection.
- **Encrypted Per-Account Isolation:** Each user account's study snapshot is encrypted at rest in IndexedDB using **AES-256-GCM** backed by a **non-extractable WebCrypto `CryptoKey`**; live plaintext mirrors are wiped immediately on sign-out.
- **Native WebView Security Guard:** Embedded Rust/Tauri child WebViews enforce strict `http://` / `https://` protocol validation to prevent scheme injection (`file://`, `javascript:`, `data:`).
- **Offline Portability:** Full single-file JSON offline backup & restore across workspaces, notes, flashcards, whiteboards, themes, and bookmarks.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Desktop Shell** | Tauri v2, Rust, Native Multi-WebView (`WebviewBuilder`) |
| **Frontend UI** | React 19, TypeScript, Tailwind CSS v4, Vite 6, Zustand |
| **Documents & Math** | PDF.js, JSZip, Mammoth (DOCX), SheetJS (XLSX), KaTeX, Custom Recursive-Descent Math Engine |
| **Computer Vision & Audio** | MediaPipe Tasks Vision (Local WASM), Web Audio API Procedural Synthesizer |
| **Storage & Crypto** | WebCrypto API (AES-256-GCM, PBKDF2-SHA256), IndexedDB, Local Storage |
| **CI/CD & Packaging** | GitHub Actions Cross-Platform Matrix (Windows NSIS/MSI, macOS Universal DMG, Linux AppImage/DEB) |

---

## Author & License

**Engineered by Abolfazl Omidi**

Copyright © 2026 Abolfazl Omidi. All rights reserved.  
See [LICENSE](LICENSE) for full binary distribution terms.

<div align="center">

<img src="app/assets/logo.png" width="140" alt="LULU Downloader Logo" />

# LULU Downloader

**The only downloader you need — fast, modern, multi-protocol desktop downloader & browser companion.**

[![GitHub Stars](https://img.shields.io/github/stars/n00bZer0/LULU-Downloader?style=for-the-badge)](https://github.com/n00bZer0/LULU-Downloader/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/n00bZer0/LULU-Downloader?style=for-the-badge)](https://github.com/n00bZer0/LULU-Downloader/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/n00bZer0/LULU-Downloader?style=for-the-badge)](https://github.com/n00bZer0/LULU-Downloader/issues)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](LICENSE)

[Report Bug](https://github.com/n00bZer0/LULU-Downloader/issues/new?template=bug_report_en.yml) · [Request Feature](https://github.com/n00bZer0/LULU-Downloader/issues/new?template=feature_request_en.yml) · [Firefox Add-on](https://addons.mozilla.org/firefox/addon/lulu-downloader-for-browser/)

</div>

---

## Features

- **Fast Multi-Threaded Engine:** Smart dynamic chunking without post-download file merging, auto-bandwidth detection, and browser-like TLS fingerprints.
- **All-in-One Protocol & Platform Support:**
  - `HTTP / HTTPS`, `FTP`, `Magnet / BitTorrent`, `M3U8`, `MPEG-DASH`, `eD2k`
  - `YouTube`, `Bilibili` (video/audio/subtitles/playlists)
  - `GitHub`, `HuggingFace`, `arXiv`
- **Browser Extension (Chrome / Edge / Firefox / Firefox for Android):**
  - Intercept browser downloads automatically and send them to **LULU Downloader**
  - Detect webpage audio/video & M3U8 streams with one-click capture
  - Strictly local communication (`127.0.0.1` / `localhost` enforced by CSP)
- **Cross-Platform Native UI:** Built with Python 3.13 + PySide6 Fluent Widgets.
- **Automation Friendly:** `aria2`-compatible JSON-RPC API and CLI (`ghd`).

---

## Supported Platforms

| Platform | Minimum Version | Architectures |
| :--- | :--- | :--- |
| **Windows** | Windows 10+ | `x86_64` / `arm64` |
| **macOS** | macOS 13.0+ | `x86_64` / `arm64` |
| **Linux** | `glibc 2.35+` | `x86_64` / `arm64` |
| **Android** | Android 9.0+ | `arm64-v8a` |

---

## Run From Source

### Prerequisites
- [uv](https://docs.astral.sh/uv/) (manages Python 3.13+ and dependencies automatically)
- Git

### Steps

```powershell
git clone --recursive https://github.com/n00bZer0/LULU-Downloader.git
cd LULU-Downloader

# Install Python 3.13+ and all dependencies
uv sync

# (Optional) Rebuild Qt binary resources if you edit assets or translations
uv run pyside6-rcc app/assets/resources.qrc -binary -o app/assets/resources.rcc

# Launch LULU Downloader
uv run python LULU-Downloader.py
```

### Run Tests

```powershell
uv run pytest -m "not network" -q
```

---

## Build Browser Extension (Chrome / Edge / Firefox)

Requires **Node.js 20+** and **npm 10+**:

```powershell
git submodule update --init --recursive
cd browser_extension/app
npm install
npm run build
```

Build outputs:
- **Chrome / Edge (Load unpacked):** `browser_extension/chromium/`
- **Firefox / Firefox for Android:** `browser_extension/firefox/`

---

## License & Attribution

Distributed under the **GNU General Public License v3.0** ([LICENSE](LICENSE)).

Based on the open-source [Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) project, customized and rebranded as **LULU Downloader**.

<div align="center">
  <img src="https://picanam.com/img/logo.png" alt="PicaNam Logo" width="96" height="96">
  <h1>PicaNam</h1>
  <p><strong>Ultra-fast, native photo & video viewer and organizer for Windows — with non-destructive EXIF/XMP editing and 100% offline AI face clustering.</strong></p>

  <p>
    <a href="https://picanam.com"><strong>Official Website</strong></a> •
    <a href="https://picanam.com/en/download.html"><strong>Download Latest Release</strong></a> •
    <a href="https://github.com/LetUsGeek/PicaNam/issues"><strong>Report a Bug / Request Feature</strong></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(64--bit)-0078D6?logo=windows" alt="Platform">
    <img src="https://img.shields.io/badge/Architecture-Native%20Desktop%20(No%20Electron)-brightgreen" alt="Native">
    <img src="https://img.shields.io/badge/Privacy-100%25%20Offline%20%7C%20Zero%20Telemetry-blueviolet" alt="Privacy">
    <img src="https://img.shields.io/badge/Languages-EN%20%7C%20FR%20%7C%20ES%20%7C%20DE%20%7C%20IT%20%7C%20ZH%20%7C%20JA-orange" alt="Languages">
  </p>
</div>

---

## Overview

**PicaNam** is a lightweight, high-performance desktop media viewer and organizer built natively for Windows. Designed for photographers, digital archivists, and users managing massive local collections, it bridges the gap between instant-loading classic viewers and modern metadata/AI organization—without heavy runtimes, subscriptions, or cloud lock-in.

> 💡 *This repository hosts official release binaries, documentation, changelogs, and community issue tracking for PicaNam. Visit [picanam.com](https://picanam.com) for full details and multilingual guides.*

---

## Screenshots

<div align="center">
  <img src="https://picanam.com/en/documentation/img/main.jpg" alt="PicaNam Main Interface" width="800">
  <p><em>Fast multi-threaded thumbnail browsing, instant preview, and integrated EXIF/XMP metadata inspector.</em></p>
</div>
<div align="center">
  <img src="https://picanam.com/en/documentation/img/cleanup.png" alt="PicaNam Clean-Up options" width="800">
  <p><em>Fast multi-threaded thumbnail browsing, instant preview, and integrated EXIF/XMP metadata inspector.</em></p>
</div>
<div align="center">
  <img src="https://picanam.com/en/documentation/img/cleanup.png" alt="PicaNam faces detection" width="800">
  <p><em>Fast multi-threaded thumbnail browsing, instant preview, and integrated EXIF/XMP metadata inspector.</em></p>
</div>
<div align="center">
  <img src="https://picanam.com/en/documentation/img/editor.jpg" alt="PicaNam photo editor" width="800">
  <p><em>Fast multi-threaded thumbnail browsing, instant preview, and integrated EXIF/XMP metadata inspector.</em></p>
</div>

---

## Key Features

### ⚡ True Native Speed & Low Footprint
- **Instant Startup:** Compiled natively for Windows without Electron, Chromium, or heavy virtual machines.
- **Multi-Threaded Thumbnail Engine:** Smoothly browse, cull, and sort folders containing tens of thousands of high-resolution photos and videos with minimal RAM usage.
- **Hardware-Accelerated Video:** Fluid playback and frame extraction leveraging GPU decoding (**NVIDIA NVENC/CUVID**, **AMD AMF**, **Intel QSV**).

### 🏷️ Standards-Compliant Metadata (EXIF, XMP, IPTC)
- **Non-Destructive Editing:** View, edit, and batch-update standard metadata tags directly inside your media files.
- **MWG Regions Compatibility:** Full support for the Metadata Working Group (MWG) face region standard—ensuring your tagged faces remain portable across other photo management tools.
- **Sidecar & Embedded Support:** Clean handling of embedded metadata without proprietary database lock-in.

### 🧠 100% Local AI Processing
- **On-Device Face Detection & Clustering:** Powered locally via **ONNX Runtime** to automatically detect and group people across your library.
- **Complete Privacy:** Zero cloud uploads, no user account required, and zero telemetry. Your personal archives never leave your hard drive.

### 🌍 Multilingual Interface
Available out of the box in **7 languages**: English, Français, Español, Deutsch, Italiano, 简体中文, and 日本語.

---

## Why PicaNam?

| Feature | PicaNam | Legacy Viewers | Modern Cloud / Electron Apps |
| :--- | :---: | :---: | :---: |
| **Instant startup & low RAM** | ✅ Native | ✅ Native | ❌ Heavy |
| **Multi-threaded large folder browsing** | ✅ Yes | ⚠️ Limited | ⚠️ Variable |
| **Modern EXIF / XMP / MWG Face Regions** | ✅ Full | ❌ Basic / None | ⚠️ Often proprietary DB |
| **Offline AI Face Clustering** | ✅ Local ONNX | ❌ No | ❌ Usually Cloud-only |
| **100% Offline & No Account Required** | ✅ Yes | ✅ Yes | ❌ Rarely |

---

## Installation

1. Download the latest installer or portable archive from the [**Releases page**](https://picanam.com/en/download.html) or directly from [**picanam.com**](https://picanam.com).
2. Run the setup on **Windows 10** or **Windows 11** (64-bit).
3. Point PicaNam to any local or network folder—no initial library import or mandatory database lock-in required.

---

## Feedback & Support

Found a bug, have a format compatibility request, or want to suggest a feature?
- Open an issue in the [**Issues tab**](https://github.com/LetUsGeek/PicaNam/issues).
- Check documentation and updates at **[https://picanam.com](https://picanam.com)**.

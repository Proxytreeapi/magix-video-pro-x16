<h1 align="center">Magix Video Pro X16 - Multi-Cam NLE and Color Suite for Windows 10/11</h1>

<p align="center"><i>Magix Video Pro X16 is a professional non-linear editor for Windows used by event videographers, multicam editors, and post-production generalists. This page documents requirements, configuration paths, format behavior, shortcuts, CLI flags, and known fixes for the X16 build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ea580c?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Magix Video Pro X16 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://proxytreeapi.github.io/magix-video-pro-x16/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Magix Video Pro X16 is a timeline-based NLE built around multicam sync, primary and secondary color correction, and hardware-accelerated export. It targets Windows workstations with discrete GPUs and multicore CPUs.

### What It Does

Imports camera media from cards and drives, synchronizes up to four angles by timecode or audio waveform, applies color grading and effects at native resolution, and renders to 4K or platform-ready social presets.

### Who It Is For

Event and wedding videographers, small studios producing multicam deliverables, and editors who want color and multicam tooling without a subscription model. Familiarity with standard NLE conventions (in/out points, tracks, compound clips) is assumed.

### What Ships in the Build

Installer for Windows 10/11 x64, the core editing application, proxy generation and transcoding helpers, a hardware encoder bridge for NVENC/QSV/AMF, and bundled title templates and effect packs. License activation is handled through the Magix Service Center component.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | Intel Core i5 6th gen / AMD Ryzen 5 1000 series, 4 cores | Intel Core i7 10th gen / AMD Ryzen 7 3000 series, 8 cores |
| RAM | 8 GB | 16 GB or more for 4K multicam |
| GPU or display | DirectX 11 GPU, 1920x1080 display | DirectX 12 GPU with 4 GB VRAM, 2560x1440 or higher |
| Storage | 20 GB free for install plus scratch space | SSD for cache and proxies, separate drive for media |
| Multicam angles | 2 synchronized streams at 1080p | 4 synchronized streams at 1080p or 2 at 4K |

## Key Features

* **Multicam Sync** , aligns up to four clips by timecode or audio waveform and switches angles from a single viewer.
* **Primary and Secondary Grading** , applies lift, gamma, gain, and hue curves per clip with optional scopes overlay.
* **Proxy Workflow** , generates reduced-resolution proxies for 4K source media so timeline playback stays responsive.
* **Hardware Export** , offloads H.264 and HEVC encoding to NVENC, Intel Quick Sync, or AMD AMF when the GPU supports it.
* **Social Presets** , renders to 1080p and 4K vertical, square, and widescreen targets with safe-area guides.
* **Effect Stack** , chains color, stabilization, and audio effects per clip with reorderable order.
* **Project Archives** , collects media by reference or by copy into a single folder for transport to another workstation.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%APPDATA%\MAGIX\Video_Pro_X16\` | Per-user preferences, window layout, and recent project list |
| `%LOCALAPPDATA%\MAGIX\Video_Pro_X16\Cache\` | Thumbnail, waveform, and preview render cache |
| `%LOCALAPPDATA%\MAGIX\Video_Pro_X16\Proxies\` | Generated proxy files mapped to source media |
| `%PROGRAMDATA%\MAGIX\Video_Pro_X16\` | Machine-wide preset and template library |
| `%PROGRAMDATA%\MAGIX\ServiceCenter\Logs\` | Activation and licensing logs |
| `%APPDATA%\MAGIX\Video_Pro_X16\Keyboard\` | Exported and imported shortcut schemes |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| Preview resolution | Half (1/2) | Raise to Full only when GPU headroom allows |
| Proxy generation | Prompt on import | Switch to Always for 4K source libraries |
| Hardware encoder | Auto-detect | Force NVENC or QSV if Auto misdetects the GPU |
| Cache location | `%LOCALAPPDATA%` | Relocate to a fast SSD with free space |
| Autosave interval | 5 minutes | Lower to 2 minutes for long multicam sessions |
| Update channel | Stable | Beta channel exposes pre-release fixes |
| Telemetry | Enabled | Toggle in Preferences, Online section |

## Format Comparison

Export behavior differs by target and hardware. Numbers below reflect typical 1080p30 multicam projects on a mid-range discrete GPU.

| Export target | Codec / container | Typical bitrate | Hardware path | When to pick |
|---|---|---|---|---|
| YouTube 4K | HEVC / MP4 | 45 to 60 Mbps | NVENC / QSV / AMF | Final upload to YouTube at 2160p |
| Social vertical | H.264 / MP4 | 16 to 20 Mbps | NVENC / QSV / AMF | Reels, Shorts, TikTok 1080x1920 |
| Archive master | ProRes 422 / MOV | 147 Mbps | CPU only | Handoff to another NLE or color suite |
| Broadcast delivery | H.264 / MXF | 50 Mbps CBR | CPU only | Fixed-bitrate delivery to a broadcaster |
| Blu-ray disc | H.264 / M2TS | 25 to 35 Mbps | CPU only | Authoring a physical disc |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Play / pause timeline | `Space` |
| Set in point | `I` |
| Set out point | `O` |
| Split clip at playhead | `T` |
| Ripple delete selection | `Delete` |
| Switch active multicam angle 1 to 4 | `1` / `2` / `3` / `4` |
| Add marker | `M` |
| Undo | `Ctrl+Z` |
| Export timeline | `Ctrl+E` |
| Toggle full-screen preview | `Ctrl+Shift+F` |

## Command-Line Options

The installer and helper binaries accept the following flags for unattended setup and project inspection.

| Flag | Argument | Purpose |
|---|---|---|
| `/S` | none | Silent install using the bundled configuration |
| `/D=` | path | Set install directory, must be last argument |
| `/LOG` | path | Write installer log to a specific file |
| `--project` | `.mvp` path | Open a project directly on application launch |
| `--export` | preset name | Render the open project using a named export preset |
| `--proxy` | `on` or `off` | Force proxy generation state for the session |
| `--gpu` | `nvenc`, `qsv`, `amf`, `cpu` | Override hardware encoder selection |
| `--safe-mode` | none | Launch with effects and GPU accel disabled |

```bash
VideoProX16.exe --project "D:\Projects\Wedding_A.mvp" --gpu nvenc --export "YouTube 4K"
```

| Exit Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Invalid argument or missing project file |
| 2 | Export failed, encoder unavailable |
| 3 | License validation failed |
| 4 | Project opened read-only due to missing media |

## Troubleshooting

### Multicam angles drift out of sync after import

Audio-based sync can misalign clips on cameras with different sample rates.

1. Confirm each clip reports the same sample rate in the Media Pool properties.
2. Re-run sync using timecode instead of audio waveform where cameras recorded it.
3. Nudge any remaining offset manually and lock the multicam compound clip.
4. Save the project before editing so the fix persists to the `.mvp` file.

### Export stalls at a fixed percentage with NVENC selected

The GPU encoder queue can stall on driver versions older than the recommended branch.

1. Switch the encoder to CPU in export settings and re-run to confirm the source is valid.
2. Update the GPU driver to the vendor's Studio or Pro branch.
3. Re-select NVENC and reduce concurrent export jobs to one.
4. If it still stalls, run the app with `--safe-mode` and export to ProRes as an archive master.

### Preview playback drops frames on 4K timelines

Timeline playback is limited by cache and proxy availability.

1. Set Preview resolution to Quarter (1/4) in the Program Monitor.
2. Enable proxy generation and wait for the background job to complete.
3. Move the cache location to an SSD with at least 50 GB free.
4. Disable scopes and the effect stack on clips not being graded.

### Activation fails behind a corporate proxy

The Service Center cannot reach Magix licensing servers through an intercepting proxy.

1. Open `%PROGRAMDATA%\MAGIX\ServiceCenter\Logs\` and read the most recent log for the failing endpoint.
2. Allow the documented hostnames through the proxy for the workstation account.
3. Re-run activation from the Service Center, not the application.
4. If offline activation is required, request an offline license file from Magix support.

## FAQ

### Can I open an X16 project in an older Video Pro version?

No. Project files are upgraded on save in X16 and are not backward compatible. Keep a copy of the pre-upgrade `.mvp` if you may need to reopen it in an earlier release.

### Does X16 support variable frame rate phone footage?

It imports VFR clips but can show audio drift on long recordings. Transcode to constant frame rate with the bundled helper before editing multicam sequences that mix phone and camera footage.

### Can exports run in the background while I keep editing?

Yes, with limits. Background rendering works for CPU exports, but hardware encoder exports can contend with preview playback. Cap concurrent export jobs to one for reliable results.

## Notes

Magix, Video Pro, and the Magix logo are trademarks of MAGIX Software GmbH. Windows is a trademark of Microsoft Corporation. Features, file formats, and hardware support described here reflect the X16 release and may change in later versions.
<div align="center">

![Q-Capture toolbar](assets/branding/q-capture-toolbar.png)

# Q-Capture

### Smart Quick Capture for Windows

[![Latest Release](https://img.shields.io/github/v/release/wangdigi/Q-Capture-Releases?label=latest)](https://github.com/wangdigi/Q-Capture-Releases/releases/latest)
![Windows x64](https://img.shields.io/badge/Windows-x64-6940a0)
![Freeware](https://img.shields.io/badge/license-proprietary%20freeware-6940a0)
![Offline OCR](https://img.shields.io/badge/OCR-offline-6940a0)
![Languages](https://img.shields.io/badge/UI-English%20%7C%20Vietnamese%20%7C%20Korean-6940a0)

</div>

Q-Capture is a lightweight, privacy-focused Windows screen capture utility
with editing, redaction, image customization and offline OCR. It runs locally
without telemetry or automatic network transmission.

## Download

Download **Q-Capture v1.3.4** from the [stable release](https://github.com/wangdigi/Q-Capture-Releases/releases/tag/v1.3.4).
The original v1.3.0 through v1.3.3 releases remain available in the release archive.
The portable Windows x64 ZIP needs no installer or administrator privileges.

The current executable is **not Authenticode-signed**. Verify the supplied
`SHA256SUMS.txt` before running it:

```powershell
Get-FileHash .\QCapture-1.3.4-win-x64.zip -Algorithm SHA256
```

## Capture and edit

![Region capture](assets/screenshots/region-capture.png)

Capture regions, windows, full screens, freehand shapes and ellipses across
multi-monitor mixed-DPI layouts. Open the result in Q-Editor for annotation,
crop, resize, blur, pixelate and export.

![Editor](assets/screenshots/editor.png)

![Solid redaction](assets/screenshots/solid-redaction.png)

Solid redaction permanently conceals selected pixels in exported images.

The editor preserves native image resolution and provides mouse-wheel zoom, 100% and Fit
controls, image dimensions and size information, compact Color/Thickness/Size controls,
Open Image, Extract Text, Copy and Save. It uses one native Windows title bar and standard
maximize, minimize, restore and Taskbar behavior.

## Offline OCR

Extract text locally from captures and imported images using bundled Tesseract
models for English, Vietnamese and Korean. OCR does not upload images or text
and does not alter the source image.

Automatic detection supports mixed English, Vietnamese and Korean text; manual language
selection remains available.

## Customization and workflow

Configure watermark, date/time and image border decoration in Settings. Use
global hotkeys, clipboard export, the system tray and optional taskbar icon.

![Settings](assets/screenshots/settings-dark.png)

![Korean settings](assets/screenshots/settings-korean.png)

## Requirements

Windows 10 or later on x64 hardware. Extract the portable ZIP to a
user-writable folder and run `QCapture.exe`.

## Privacy, licensing and support

Q-Capture is proprietary closed-source freeware published by HVH Digi. See
[LICENSE.txt](LICENSE.txt), [PRIVACY.md](PRIVACY.md), [SECURITY.md](SECURITY.md)
and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Website: [q-capture.hvhdigi.com](https://q-capture.hvhdigi.com/) ·
[User guide](https://q-capture.hvhdigi.com/docs/)

Copyright (c) 2026 Hoang Van Hoi (Wang) / HVH Digi.

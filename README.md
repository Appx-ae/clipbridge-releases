<div align="center">

# ClipBridge

**Copy on your iPhone, paste on your computer. Your devices talk directly over your home Wi-Fi, with no cloud in between. Mac and Windows.**

[![Latest Release](https://img.shields.io/github/v/release/Appx-ae/clipbridge-releases?label=download&color=7c3aed)](https://github.com/Appx-ae/clipbridge-releases/releases/latest)
[![License](https://img.shields.io/badge/license-Proprietary%20%C2%B7%20All%20Rights%20Reserved-334155)](./LICENSE)
[![macOS](https://img.shields.io/badge/Mac-Apple%20Silicon%20%26%20Intel-111827?logo=apple&logoColor=white)](https://github.com/Appx-ae/clipbridge-releases/releases/latest)
[![Windows](https://img.shields.io/badge/PC-Windows%2010%2F11%2064--bit-2563eb)](https://github.com/Appx-ae/clipbridge-releases/releases/latest)
[![Appx](https://img.shields.io/badge/store-appx.ae-0284c7)](https://www.appx.ae/apps/clipbridge)

[**Download**](#download) · [**First-Time Install**](#first-time-install) · [**Free vs Pro**](#free-vs-pro) · [**Verify Your Download**](#verify-your-download) · [**Security**](./SECURITY.md) · [**Official Site**](https://www.appx.ae/apps/clipbridge)

</div>

---

## Download

Get the latest official installer from **[appx.ae/apps/clipbridge](https://www.appx.ae/apps/clipbridge)** or the **[Latest Release](https://github.com/Appx-ae/clipbridge-releases/releases/latest)**:

| Platform | File to Download |
|---|---|
| **macOS · Apple Silicon (M1 / M2 / M3 / M4)** | `ClipBridge-<version>-arm64.dmg` |
| **macOS · Intel** | `ClipBridge-<version>.dmg` |
| **Windows · 64-bit (Windows 10 / 11)** | `ClipBridge-Setup-<version>.exe` |

*(Ignore `.tar.gz`, `.sig` and `latest.json` files. ClipBridge uses those to update itself.)*

## First-Time Install

- **macOS:** Open the `.dmg` and drag **ClipBridge** into **Applications**. Official Mac builds are signed with an Apple Developer ID and notarized by Apple, so they open without warnings.
- **Windows:** Run the `.exe` installer. If Windows SmartScreen appears, click **More info**, then **Run anyway**. You only need to do this once.

After that, ClipBridge updates itself.

## How It Works

1. Open ClipBridge on your computer. It shows an address and a PIN.
2. On your phone, open that address in Safari or Chrome and enter the PIN.
3. Copy on one device, paste on the other. Everything stays on your home network.

## Free vs Pro

| | Free | Pro / Appx Pass |
|---|---|---|
| Text between devices | One phone or computer | More devices |
| Pictures and files | | Yes |
| Clip history | Last 10 | Last 200 |

Get Pro or the Appx Pass at **[appx.ae/pricing](https://www.appx.ae/pricing)**.

## Verify Your Download

Every release includes `SHA256SUMS.txt`. Compare it with your file:

- **macOS:** `shasum -a 256 ClipBridge-<version>-arm64.dmg`
- **Windows (PowerShell):** `Get-FileHash .\ClipBridge-Setup-<version>.exe -Algorithm SHA256`

ClipBridge is only sold on **appx.ae**. If you paid someone else for it, you were sold a copy.

---

Copyright (c) 2026 walidriachy. All rights reserved. See [LICENSE](./LICENSE).

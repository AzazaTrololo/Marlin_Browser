<p align="center">
  <img src="logo.jpeg" alt="Marlin Browser" width="220">
</p>

<p align="center">
  <a href="https://github.com/AzazaTrololo/Marlin_Browser/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/AzazaTrololo/Marlin_Browser?style=flat-square"></a>
  <img alt="Chromium 159" src="https://img.shields.io/badge/Chromium-159-4285F4?style=flat-square&logo=googlechrome&logoColor=white">
  <img alt="Windows 10 | 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square">
  <img alt="Free" src="https://img.shields.io/badge/price-free-2ea44f?style=flat-square">
  <a href="https://github.com/AzazaTrololo/Marlin_Browser/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/AzazaTrololo/Marlin_Browser/total?style=flat-square"></a>
</p>

# Marlin Browser

A free browser for Windows with isolated profiles, built on Chromium 159.
Each profile has its own cookies, storage, proxy and browser fingerprint.
Profiles are managed from a small local app.

This repository contains release builds only, no source code.

## Features

- **Isolated profiles** — separate cookies, storage and data for each profile.
- **Host twin fingerprint** — a profile reports your own PC's hardware and
  changes only what identifies the profile (canvas and WebGL noise).
- **Proxy per profile** — HTTP and SOCKS5, with or without a password.
  Time zone, languages and WebRTC follow the proxy's exit IP.
- **Fingerprint settings** — "Hardware" and "Noise" sections per profile.
- **WebRTC control** — Auto, Block, Spoof (proxy IP) or Real, per profile;
  no WebRTC DNS leaks in Auto, Block and Spoof.
- **Paste a proxy** — one line like `socks5://user:pass@host:port` fills
  everything in.
- **Tabs are kept** — a profile reopens the tabs it had when it was stopped.
- **Chrome 159** — profiles report themselves as Chrome 159.0.8154.59.
  H.264 and AAC codecs are included.

## Fingerprint checkers

Marlin 0.1.0 (windows profile) was checked on 2026-12-21 and passed clean on:

| checker | result |
|---|---|
| [fingerprint.com](https://fingerprint.com/demo/) | ✅ clean |
| [CreepJS](https://abrahamjuliot.github.io/creepjs/) | ✅ clean |
| [BrowserScan](https://www.browserscan.net/) | ✅ clean |
| [Pixelscan](https://pixelscan.net/) | ✅ clean |
| [Adscore](https://www.adscore.com/) | ✅ clean |
| [DataDome](https://datadome.co/) | ✅ passed |
| [HUMAN Security](https://www.humansecurity.com/) | ✅ passed |
| [fingerlab.dev](https://fingerlab.dev/checker) (ours) | ✅ clean |

Checkers change over time; results are for this release.

Check your own profile on our fingerprint checker:
**[fingerlab.dev/checker](https://fingerlab.dev/checker)**

## Install

1. Download the `marlin-<version>-win-x64.zip` archive from
   [Releases](https://github.com/AzazaTrololo/Marlin_Browser/releases/latest).
2. Unpack it to any folder.
3. Run `marlin.cmd`.

The files are not code-signed, so Windows SmartScreen may warn on first run:
click "More info", then "Run anyway". Each release links to a VirusTotal scan.

## Quick start

1. Press **Capture host** — Marlin reads your PC's characteristics once.
2. Press **New profile**, give it a name and, optionally, a proxy.
3. Press **Build donor**, then **Start**.

All data is kept in the `data\` folder next to `marlin.cmd`. To uninstall,
delete the folder.

## Good to know

- Profiles on one PC share its hardware; they differ by noise and network
  settings.
- Without a proxy, a profile uses your real IP, time zone and language.
- Proxy passwords are stored in clear text in `data\profiles\`.
- Widevine is not included. If Google Chrome is installed, Marlin copies its
  Widevine module into the profile; otherwise the profile downloads it from
  Google.
More details: [CHANGELOG.md](CHANGELOG.md).

## Roadmap

Planned for the next versions:

- **Fingerprint library** — ready-made fingerprints to choose from.
- **Your own fingerprints** — add and use fingerprints of your own.
- **Android profiles** — mobile browser profiles.
- **CDP automation** — drive profiles over the Chrome DevTools Protocol with
  Playwright, Puppeteer and similar tools.
- **Profile API** — create and manage profiles from your own code.

## Requirements

- Windows 10 or 11, 64-bit
- About 500 MB of free disk space
- A graphics driver with WebGPU support

## Use policy

Marlin is made for privacy, testing and multi-profile work. Fraud, ban
evasion and access to other people's accounts are not allowed — see
[AUP.md](AUP.md).

## License

Marlin is based on [Chromium](https://www.chromium.org/). License notices are
in the `licenses\` folder of each release. Google Chrome, Chromium and
Widevine are trademarks of Google LLC; Marlin is not affiliated with Google.

## Contact

Telegram: https://t.me/Azaza_trololo

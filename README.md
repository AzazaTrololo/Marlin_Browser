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

## Screenshots

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/profiles-dark.png">
  <img src="screenshots/profiles-light.png" alt="Profile manager: list of profiles with folders, proxies and status">
</picture>

| Proxy per profile | Network and language |
|---|---|
| <img src="screenshots/profile-proxy.png" alt="Profile card: name, folder, notes and proxy"> | <img src="screenshots/profile-network.png" alt="Profile card: DNS, WebRTC, hidden ports, languages and time zone"> |

The profiles and proxies shown are made up.

## Features

- **Isolated profiles** — separate cookies, storage and data for each profile.
- **Host twin fingerprint** — a profile reports your own PC's hardware and
  changes only what identifies the profile (canvas noise, fonts).
- **Proxy per profile** — HTTP and SOCKS5, with or without a password.
  Time zone, languages and WebRTC follow the proxy's exit IP.
- **Fingerprint settings** — "Hardware" and "Noise" sections per profile.
- **Fonts per profile** — each new profile has its own set; draw another one or
  choose by hand.
- **Fingerprint as a file** — export it to JSON, edit it in any text editor,
  import it back or into another profile.
- **WebRTC control** — Auto (proxy IP), Block or Real, per profile; no
  WebRTC DNS leaks behind a proxy in Auto and Block.
- **DNS control** — names are looked up by the proxy or by DNS over HTTPS
  through it, never by the DNS of your PC; **Check DNS** shows what a site sees.
- **Hidden ports** — ports of remote control programs on your PC look closed to
  sites.
- **Paste a proxy** — one line like `socks5://user:pass@host:port` fills
  everything in.
- **Cameras and microphones per profile** — each new profile has its own
  device names, and the devices work.
- **Automation** — a local API; drive profiles with
  [Patchright](#automation) (recommended), Playwright or Puppeteer.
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
3. Press **Start**.

All data is kept in `%LOCALAPPDATA%\marlin`, one folder for all versions. To
uninstall, delete it and the program folder.

## Move profiles to another PC

1. Stop the profiles, press **Export** and set a password for the file.
2. Copy the `.marlin` file to the other PC and press **Import** there.
3. If that PC has no host capture yet, make one, then build the fingerprints.

Whoever has the file and its password gets into the accounts. A forgotten
password cannot be recovered. Do not use the same profile on both PCs at once.

## Automation

**We recommend [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright-python)
for automation.** It is a drop-in replacement for Playwright that does not send
`Runtime.enable`, a command web pages can use to detect automation. Start the
profile in `strict` mode: Marlin then refuses that command altogether.

| driver | mode | |
|---|---|---|
| **Patchright** | `strict` | **recommended** |
| Playwright, Puppeteer | `compat` | works, but `Runtime.enable` is sent and pages may notice it |

```
pip install patchright requests
```

No `patchright install` is needed: the script connects to the Marlin profile.
Marlin must be running.

### Without a window

Add `"headless": true` to the start and no window opens:
`{"automation": "strict", "headless": true}`. The profile keeps the screen and
window size of its fingerprint, and its cookies and tabs are saved on stop.

### Use an existing profile

```python
import os, pathlib, requests
from patchright.sync_api import sync_playwright

API = "http://127.0.0.1:8199"
PROFILE = "<profile id>"  # GET /api/profiles lists them
token = pathlib.Path(os.environ["LOCALAPPDATA"], "marlin", "manager-token").read_text().strip()
headers = {"X-Marlin-Token": token}

r = requests.post(f"{API}/api/profiles/{PROFILE}/start", headers=headers,
                  json={"automation": "strict"})
r.raise_for_status()
try:
    with sync_playwright() as p:
        browser = p.chromium.connect_over_cdp(r.json()["cdp"]["http"])
        page = browser.contexts[0].new_page()  # the profile's own context
        page.goto("https://example.com")
        print(page.title())
finally:
    requests.post(f"{API}/api/profiles/{PROFILE}/stop", headers=headers)
```

### Full cycle: create, open a site, close, delete

The script makes a temporary profile and removes it at the end, also after an
error. **Deleting a profile erases its cookies and logins for good.**

```python
import os, pathlib, requests
from patchright.sync_api import sync_playwright

API = "http://127.0.0.1:8199"
token = pathlib.Path(os.environ["LOCALAPPDATA"], "marlin", "manager-token").read_text().strip()
api = requests.Session()
api.headers["X-Marlin-Token"] = token


def call(method, path, **body):
    r = api.request(method, API + path, json=body or None)
    if not r.ok:
        raise SystemExit(f"{r.status_code}: {r.json()['error']}")
    return r.json()


# 1. Create a profile. A proxy is optional: proxy="socks5://user:pass@host:port"
profile = call("POST", "/api/profiles", name="Demo", persona="windows")
path = f"/api/profiles/{profile['id']}"
try:
    if not profile["has_donor"]:
        raise SystemExit("Press Capture host in Marlin once, then run this again")

    # 2. Start it and connect
    cdp = call("POST", path + "/start", automation="strict")["cdp"]
    with sync_playwright() as p:
        browser = p.chromium.connect_over_cdp(cdp["http"])
        page = browser.contexts[0].new_page()

        # 3. Open a site
        page.goto("https://example.com")
        print(page.title())
finally:
    # 4. Stop the profile and delete it with all its data
    call("POST", path + "/stop")
    call("DELETE", path)
```

### Tips

- Work in `browser.contexts[0]`. `browser.new_context()` has none of the
  profile's cookies and gets a 1280x720 page size.
- Do not set a user agent, time zone, locale or geolocation in the script: the
  profile sets them, and Marlin refuses the override.

The full API reference opens from the **API** section of the manager
(`http://127.0.0.1:8199/api-docs`).

## Update

Close Marlin (tray icon → Quit), unpack the new version next to the old one and
start it: your profiles are there. Profiles of 0.1.1 and older are copied from
that version's `data\` folder on the first start; the old folder is not changed.

## Good to know

- Profiles on one PC share its hardware; they differ by noise, fonts and
  network settings.
- Without a proxy, a profile uses your real IP, time zone and language.
- Proxy passwords are stored in clear text in the data folder.
- Widevine is not included. If Google Chrome is installed, Marlin copies its
  Widevine module into the profile; otherwise the profile downloads it from
  Google.
More details: [CHANGELOG.md](CHANGELOG.md).

## Roadmap

Planned for the next versions:

- **Fingerprint library** — ready-made fingerprints to choose from.
- **Android profiles** — mobile browser profiles.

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

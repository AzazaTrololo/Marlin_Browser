# Changelog

All notable changes to Marlin Browser are listed here. Versions follow
[Semantic Versioning](https://semver.org/). Each release names the Chromium
version it is built on and the Marlin patch round.

## [0.1.1] — 2026-12-21

Chromium 159.0.8154.59, patch round `c1b3`.

### Added

- **WebRTC mode per profile:** Auto (default, as in 0.1.0), Block (no IP
  addresses at all), Spoof (the proxy's exit IP) and Real (your PC's real IP,
  like stock Chrome).
- **Paste a proxy as one line,** for example `socks5://user:pass@host:port`,
  `host:port:user:pass`, `user:pass@host:port` or `host:port`. The manager
  fills in the type, host, port, login and password. The API accepts the same
  line.

### Fixed

- **WebRTC DNS leak.** With a proxy, websites could make the browser look up a
  host name through your own DNS resolver (outside the proxy) by sending a
  WebRTC candidate or TURN server by name. In Auto, Block and Spoof modes such
  names are no longer looked up.
- **Open tabs are restored** after a profile is stopped and started again.
  Stop now closes the browser the same way as "Exit" in the Chrome menu.

## [0.1.0] — 2026-12-21

Chromium 159.0.8154.59, patch round `c1b2`. First public release.

### Added

- **Browser core** built from Chromium 159.0.8154.59 for 64-bit Windows.
  Profiles report themselves as Chrome 159.0.8154.59.
- **windows profile ("host twin").** A profile reports the real
  characteristics of your PC and changes only what identifies the profile.
  Your PC is captured once by the manager; every profile is built from that
  capture. Speech voices are your PC's voices plus the Google network voices
  that Chrome 159 lists.
- **Per-profile canvas and WebGL noise**, stable within a profile and
  different between profiles. Audio noise is off in 0.1.0.
- **Profile manager** `marlin-manager.exe`: a single executable with a local
  web interface and HTTP API on `127.0.0.1:8199`. Create, change, delete,
  start and stop profiles; each profile has its own browser data folder.
- **Proxies per profile:** HTTP and SOCKS5, with or without a password.
  Proxies with a password go through a local relay in the manager, so the
  password is not passed to the browser.
- **Network settings from the proxy:** the time zone follows the proxy's exit
  IP; languages follow its country (23 countries, otherwise `en-US,en`, or
  your own setting); QUIC is off with a proxy; WebRTC is limited to public
  addresses and reports the exit IP with a SOCKS5 proxy, and WebRTC IP
  discovery is disabled with an HTTP proxy or when the exit IP is unknown.
- **Fingerprint settings per profile:** "Hardware" and "Noise" sections show
  your PC's values by default and warn when a changed value does not match
  your PC; an optional fingerprint base can be imported from a file.
- **Geolocation** requests from websites are denied.
- **Media codecs** H.264 and AAC are included.
- **Releases** come with `SHA256SUMS`, a minisign signature of that file and
  a VirusTotal link in the release description.

### Not included

- **Audio fingerprint noise** is off.
- **Android (mobile) profiles** — a future release.
- **Automation over the DevTools Protocol** (Playwright and similar) — a
  future release.
- **Widevine** is not part of the download (it is a Google component).
  If Google Chrome is installed on your PC, the manager copies its Widevine
  module into the profile before start; otherwise the profile downloads it
  (about 22 MB) from Google through its proxy.
- **Ready-made fingerprints** from other devices are not distributed.

### Known limitations

- Profiles on one PC share that PC's hardware characteristics (graphics,
  screen, fonts, voices). They differ by noise and network settings only.
- Without a proxy, a profile uses your real IP address, time zone and
  language.
- If you allow a geo mismatch for a profile and the time zone of the proxy's
  exit IP is unknown, the profile uses your PC's time zone.
- Camera and microphone lists are those of your PC; they are not changed per
  profile.
- Some canvas and WebGL read-back results can differ from Chrome 159. Work on
  this continues.
- HTTP proxies are less tested than SOCKS5; some proxies reject CONNECT to
  port 80 used for plain-HTTP sites when the proxy needs a password.
- Saved cookies and logins are encrypted by Windows for your user account on
  this PC. Copying the data folder to another PC loses them.
- Proxy passwords are stored in clear text in the profile settings under
  `data\profiles\`.
- The local proxy relay on `127.0.0.1` does not ask for a password: other
  programs on the same PC, including other signed-in Windows users, could use
  it while the profile runs.
- Building a profile from the PC capture may fail on PCs without WebGPU
  support.
- The manager makes two requests through each profile's proxy before start:
  `https://api.ipify.org` and `http://ip-api.com` (plain HTTP). Both see the
  proxy's exit IP.
- The manager's interface is in English, with a switch to Russian.
- The executables are not code-signed. Windows SmartScreen will warn on first
  run; on Windows 11 with Smart App Control turned on, Windows may block them.

[0.1.1]: https://github.com/AzazaTrololo/Marlin_Browser/releases/tag/v0.1.1
[0.1.0]: https://github.com/AzazaTrololo/Marlin_Browser/releases/tag/v0.1.0

# Changelog

All notable changes to Marlin Browser are listed here. Versions follow
[Semantic Versioning](https://semver.org/). Each release names the Chromium
version it is built on and the Marlin patch round.

## [0.1.6] — 2026-12-30

Chromium 159.0.8154.59, patch round `c7`.

### Added

- **Profiles without a window:** `"headless": true` in
  `POST /api/profiles/{id}/start` and in the MCP tool `marlin_start_profile`.
  Sites see the same screen and window size as with a window, and cookies and
  tabs are saved on stop. The list shows such a profile as **Running, no
  window**. Profiles still open in a window unless a script asks otherwise.

### Known limits

- Without a window, a page in full screen is lower by the height of the task
  bar.
- Quitting the manager closes the profiles started without a window.

## [0.1.5] — 2026-12-29

Chromium 159.0.8154.59, patch round `c7`.

### Added

- **Hints:** a "?" next to a field explains it and each of its options, in
  English and Russian. They open with the mouse and from the keyboard.
- **First start:** an empty list shows what to do in three steps.

### Changed

- **The manager window is redrawn:** running profiles stand out, the country of
  the proxy is written in words, the main button of a profile says **Start** or
  **Stop**, and the Fingerprint tab is much shorter.
- Text is easier to read in the light and dark themes.

### Fixed

- Messages no longer cover the buttons of the list.

## [0.1.4] — 2026-12-25

Chromium 159.0.8154.59, patch round `c7`.

### Added

- **MCP server:** AI agents can work with your profiles through the manager.

### Changed

- **New look of the manager:** the profile card has tabs, everything about
  fingerprints is on one page.
- In profiles with noise the canvas and WebGL hashes can change once.

### Fixed

- Shadows on a canvas were missing in profiles with noise.
- Smaller fixes and improvements.

## [0.1.3] — 2026-12-23

Chromium 159.0.8154.59, patch round `c6`.

### Added

- **Fonts per profile.** A new profile gets its own set of fonts; draw another
  one or choose by hand. Existing profiles keep the fonts of this PC.
- **Export and import of a fingerprint** as a JSON file you can edit in any text
  editor.
- **DNS mode and Check DNS.** Behind a proxy, site names are looked up by the
  proxy or by DNS over HTTPS through it; the check shows what a site sees.
- **Hidden ports.** Ports of remote control programs on your PC look closed to
  sites. The list can be changed in the profile.
- **Profile list:** notes with editing in place, last start, **Duplicate**, a
  warning when two profiles have the same proxy; starting many profiles can be
  interrupted.
- **Logins are protected on another PC.** A profile folder copied from another
  Windows user or PC no longer starts silently and loses its logins: Marlin
  offers export and import instead.

### Changed

- **The canvas hash of a profile with noise changes once** with this version:
  the noise is new. WebGL noise is off by default, so profiles of one PC share
  the WebGL hash of its video card.
- **Every proxy goes through the local relay of Marlin.** A proxy that forbids
  `CONNECT` to port 80 cannot open `http://` sites.
- **WebRTC behind an HTTP proxy** in Auto mode shows the IP of the proxy, as with
  SOCKS5; before, it was off. The mode Spoof is gone: it did the same as Auto,
  and profiles and scripts that use it work as Auto.
- **Scripts:** `browser.new_context(proxy=…)` is refused; set the proxy in the
  profile.
- Languages follow the country of the proxy more closely.
- Two managers cannot use one data folder at the same time.

### Fixed

- Stopping a profile on a busy computer no longer takes 20 seconds and more.
- A profile no longer opens without the manager, and so without its proxy, for
  example from the Windows taskbar or after a restart of the PC.
- WebRTC no longer shows VPN and IPv6 addresses of the PC to a site that may use
  the camera or microphone.
- An import on another PC keeps the extensions, home page and pinned tabs.
- After a change of the proxy the list no longer shows the old country and IP.
- Other fixes in the browser core and the manager.

## [0.1.2] — 2026-12-22

Chromium 159.0.8154.59, patch round `c2`.

### Added

- **Camera and microphone per profile.** A new profile shows sites its own
  plausible device names, and the camera and microphone work. The list
  **Media devices** in the profile also offers the devices of this PC (what
  existing profiles keep) and blocking.
- **Export and import of profiles.** **Export** writes the chosen profiles to
  one `.marlin` file protected by a password: settings, proxy, all cookies,
  localStorage, IndexedDB. **Import** on another PC brings them back with the
  logins. The fingerprint is built from the new PC with the same noise.
- **Check proxy** in the profile card: exit IP, country, timezone and time,
  before the profile is saved.
- **Updates keep your profiles.** All versions use one data folder,
  `%LOCALAPPDATA%\marlin`. Profiles of 0.1.1 and older are copied from their
  `data\` folder on the first start (or with "…" → **From an old version**); the old
  folder is not changed.
- **Profiles follow the browser core.** After a core update the fingerprint is
  rebuilt for the new version with the same noise. A profile opened in a newer
  core does not start in an older one.
- **Local automation API.** Start a profile with `{"automation": "strict"}`
  or `{"automation": "compat"}` and drive it with Playwright, Puppeteer or
  Patchright through a DevTools gateway of the manager. The browser itself
  opens no TCP port for DevTools. We recommend Patchright with `strict`, which
  blocks `Runtime.enable`; Playwright and Puppeteer need `compat`.
- **Quitting or restarting the manager closes profiles started with
  automation** (the browser ends when the gateway pipe closes); start them
  again afterwards.
- **API docs page** at `/api-docs` and an **API section** in the manager with
  the address, a link to the docs, and the token (show, copy, regenerate).

### Changed

- **Simpler manager window.** The port of a proxy is always visible in the
  list; hardware and noise settings are folded; what was called a donor is now
  a fingerprint. Closing a profile card with unsaved changes asks first, Enter
  saves. **Refresh** and **From an old version** moved to the "…" menu.
- **`marlin.cmd` no longer keeps data next to itself.** Set `MARLIN_HOME` to
  keep the data in a folder of your choice.
- **Proxy password is visible.** The profile editor shows the stored proxy
  password, and **Copy proxy** (in the editor and in the profile menu)
  copies the whole proxy as one line. The API returns `proxy.password`.
- **The API token is now required on every `/api` request** (except
  `GET /api/health`). Scripts that called the API without the
  `X-Marlin-Token` header now get 401 and must send the token from the API
  section or the `manager-token` file.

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

[0.1.5]: https://github.com/AzazaTrololo/Marlin_Browser/releases/tag/v0.1.5
[0.1.4]: https://github.com/AzazaTrololo/Marlin_Browser/releases/tag/v0.1.4
[0.1.3]: https://github.com/AzazaTrololo/Marlin_Browser/releases/tag/v0.1.3
[0.1.2]: https://github.com/AzazaTrololo/Marlin_Browser/releases/tag/v0.1.2
[0.1.1]: https://github.com/AzazaTrololo/Marlin_Browser/releases/tag/v0.1.1
[0.1.0]: https://github.com/AzazaTrololo/Marlin_Browser/releases/tag/v0.1.0

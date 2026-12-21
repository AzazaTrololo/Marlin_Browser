# Marlin Browser

Marlin is a web browser for Windows, free of charge, built on Chromium 159.
It runs isolated browser profiles from a small local profile manager. Each
profile has its own cookies, storage and proxy, and its own browser
fingerprint identity.

Release builds only: this repository contains the README, the changelog, the
acceptable use policy and the release archives. It does not contain source
code.

- Current version: **0.1.0** (Chromium 159.0.8154.59) — see [CHANGELOG.md](CHANGELOG.md)
- Acceptable use policy: [AUP.md](AUP.md) — by using Marlin you agree to it
- Contact: https://t.me/Azaza_trololo

## What it is for

- **Privacy.** Keep separate parts of your online life in separate profiles
  that do not share cookies, storage or a fingerprint identity.
- **Testing.** Check how websites behave for visitors with different proxies,
  time zones and languages, in a clean profile each time.
- **Multi-profile work.** Run several independent browser profiles side by
  side, for example one per client or project.

Marlin is not a tool for fraud, ban evasion or access to other people's
accounts. See [AUP.md](AUP.md) for what is not allowed.

## How it works: the "host twin" profile

In 0.1.0 there is one profile type, **windows**.

A windows profile is a twin of your own PC. The manager captures your PC's
browser characteristics once (graphics, screen, fonts, voices and similar),
and every profile reports those real values. Marlin changes only what makes a
profile identifiable as a specific profile:

- per-profile canvas and WebGL noise (audio noise is off in 0.1.0);
- with a proxy: the time zone and languages of the proxy's exit IP, and the
  WebRTC settings described under [Proxies](#proxies).

Every profile reports itself as Chrome 159.0.8154.59, whatever version of
Chrome (if any) is installed on your PC. The list of speech voices is your
PC's voices plus the list of Google network voices that Chrome 159 shows.

What this means for you:

- Profiles on the same PC share the same hardware characteristics. They
  differ by noise and by network settings, not by hardware.
- Without a proxy, a profile uses your real IP address, time zone and
  language.

## What is in 0.1.0 and what is not

| | 0.1.0 |
|---|---|
| windows profiles (host twin) | yes |
| Android (mobile) profiles | no — a future release |
| H.264 / AAC video and audio codecs | included |
| Widevine (DRM for protected streaming) | not included in the download — see below |
| Audio fingerprint noise | off |
| Automation over the DevTools Protocol (Playwright and similar) | no — a future release |
| Ready-made fingerprints from other devices | no — profiles are twins of your own PC |

**Widevine.** Widevine is a Google component. Marlin does not ship it.
If Google Chrome is installed on your PC, the manager copies its Widevine
module into the profile before the profile starts. Otherwise the profile
downloads the module (about 22 MB) from Google through its proxy, and
protected video may not play during the first minutes of a new profile.

## Install

Marlin has no installer. The archive is unpacked into any folder.

1. Download `marlin-0.1.0-win-x64.zip`, `SHA256SUMS` and `SHA256SUMS.minisig` from
   the [Releases](https://github.com/AzazaTrololo/Marlin_Browser/releases) page.
2. Check the signature of the checksum file with
   [minisign](https://jedisct1.github.io/minisign/) and the public key below:

   ```
   minisign -Vm SHA256SUMS -P RWQFJ+LFTOdXc8GS3BOm4SJgAIUtHbKQXPJeyY80SkP6P/+0Xf481e8h
   ```

3. Check the archive against `SHA256SUMS`. In PowerShell:

   ```
   Get-FileHash -Algorithm SHA256 .\marlin-0.1.0-win-x64.zip
   ```

   The hash must match the line for the archive in `SHA256SUMS`.
   PowerShell prints the hash in upper case and `SHA256SUMS` lists it in lower
   case; letter case does not matter when you compare.
4. Unpack the archive to a folder of your choice.
5. Run `marlin.cmd` from that folder. The Marlin
   Manager window opens; closing it keeps Marlin in the tray (tray menu:
   "Open manager", "Quit").

Minisign public key:

```
RWQFJ+LFTOdXc8GS3BOm4SJgAIUtHbKQXPJeyY80SkP6P/+0Xf481e8h
```

### The binaries are not code-signed

Marlin's executables are **not signed** with a code-signing certificate.

- Windows SmartScreen will probably warn you the first time you run
  `marlin-manager.exe` ("Windows protected your PC"). To run it anyway, click
  "More info", then "Run anyway" — only after you have checked the archive as
  described above.
- On Windows 11 with **Smart App Control** turned on, Windows may block
  unsigned programs without offering "Run anyway".

The minisign signature proves that `SHA256SUMS` was produced by the holder of
the Marlin key. It does not replace a code-signing certificate, and it does
not stop these warnings.

Each release description on the Releases page links to a VirusTotal scan of
that release's archive.

## First steps

The manager's interface is in English; the EN | RU switch in its header
turns it to Russian.

1. **Capture your PC.** In the manager, press "Capture host". A
   browser window opens briefly, collects your PC's characteristics and
   closes. This is done once; "Capture again" repeats it.
2. **Create a profile** with "New profile". Give it a name
   and, optionally, a proxy.
3. **Build the profile's fingerprint** with "Build donor",
   then press "Start". A profile without a fingerprint does not start.

Stop a profile with "Stop" or by closing its window.

### Proxies

- Proxy types: HTTP and SOCKS5, with or without a login and password.
- A proxy with a password is served through a local relay inside the
  manager, so the password never appears on the browser's command line.
- Before a profile with a proxy starts, the manager makes two requests
  **through that proxy**: `https://api.ipify.org` (exit IP) and
  `http://ip-api.com` (country and time zone of the exit IP; plain HTTP).
  These are the only external requests the manager itself makes. Both
  services see the proxy's exit IP.
- With a proxy, the profile gets the time zone of the exit IP and QUIC is
  turned off.
- Languages follow the exit IP's country for 23 countries; for any other
  country they are `en-US,en`. You can set the languages of a profile
  yourself.
- WebRTC: with a SOCKS5 proxy, WebRTC is limited to public addresses and
  reports the proxy's exit IP; with an HTTP proxy, or when the exit IP is
  unknown, WebRTC IP discovery is disabled.
- If the time zone of the exit IP cannot be determined, the profile does not
  start. If you allow a geo mismatch in the profile settings, it starts with
  your PC's time zone.

Geolocation requests from websites are denied in every profile.

## Where your data lives

Everything is stored in the `data\` folder next to `marlin.cmd`:

- `profiles\` — profile settings, **including proxy passwords in clear
  text**;
- `donors\` — the fingerprint of each profile;
- `user-data\<id>\` — the browser data of each profile (cookies, history,
  storage);
- `host\` — the capture of your PC;
- `base\` — the fingerprint base, if you import one;
- `manager-token` — the manager's access token for its web interface;
- `manager.log` — the manager's log (no passwords).

The folder can be moved elsewhere with the `MARLIN_HOME` environment
variable. Cookies are encrypted by Windows for your user account on this PC:
if you copy the data folder to another PC, saved cookies and logins are lost.

To uninstall, delete the folder you unpacked (with its `data\` folder).

## The local manager

- `marlin-manager.exe` listens on `127.0.0.1:8199` only. Use `--port N` for
  another port.
- If the port is busy, the manager prints a message and exits.
- It offers a web interface at `/` and a local HTTP API under `/api/`
  (profiles: create, list, change, delete, start, stop, status).
- Web pages cannot drive the API: cross-site requests are refused, and
  changes made from a browser need the manager's own token.

## System requirements

- 64-bit Windows 10 or Windows 11. Tested on Windows 10 Pro 22H2.
- A graphics driver with WebGPU support: building a profile from the PC
  capture may fail without it.
- About 500 MB of free disk space for the unpacked browser, plus space for
  profiles.

## Known limitations

See the 0.1.0 entry of [CHANGELOG.md](CHANGELOG.md#known-limitations).

## Testing

Release builds are compared against stock Chrome of the same version on the
same PC; some differences remain.

## Licenses and source code

Marlin is based on [Chromium](https://www.chromium.org/), which is distributed
under a BSD-style license. Chromium includes third-party components under
their own licenses. The license notices of Chromium and of these components,
and of the components of the manager, are included in every release archive
(the `licenses\` folder).

Marlin's own changes to Chromium and the source code of the manager are not
published. This repository distributes release builds only.

Google Chrome, Chromium and Widevine are trademarks of Google LLC. Marlin is
not affiliated with or endorsed by Google.

## Contact

- General questions and bug reports: https://t.me/Azaza_trololo
- Abuse reports: https://t.me/Azaza_trololo (see [AUP.md](AUP.md))

---

## Кратко по-русски

Marlin — бесплатный браузер для Windows на Chromium 159 с изолированными
профилями и локальным менеджером (`marlin-manager.exe`, своё окно и значок
в трее; интерфейс английский, русский — переключателем RU). В 0.1.0 есть один тип профиля — windows,
«хост-близнец»: профиль повторяет ваш ПК, а подменяется только то, что
идентифицирует профиль (шум canvas и WebGL; аудио-шум в 0.1.0 выключен; с
прокси — часовой пояс, языки и настройки WebRTC по выходному IP). Профили
Android — в одном из следующих релизов.

Важно знать:

- Профили одного ПК делят его железо (видеокарта, экран, шрифты, голоса) и
  различаются только шумом и сетевыми настройками.
- Без прокси профиль отдаёт ваши настоящие IP, часовой пояс и язык.
- Данные лежат в папке `data\` рядом с `marlin.cmd`; пароли прокси — открытым
  текстом в `data\profiles\`.
- Перед стартом профиля с прокси менеджер делает два запроса через этот
  прокси: `https://api.ipify.org` и `http://ip-api.com` (обычный HTTP). Других
  внешних запросов менеджер не делает.
- Widevine в поставку не входит. Если на ПК установлен Google Chrome, менеджер
  копирует его модуль Widevine в профиль; иначе профиль скачивает модуль
  (около 22 МБ) у Google через свой прокси.

Установка: скачайте архив, `SHA256SUMS` и `SHA256SUMS.minisig`, проверьте
подпись minisign ключом выше и SHA256 архива, распакуйте и запустите
`marlin.cmd`. Файлы **не подписаны** сертификатом: SmartScreen
предупредит при первом запуске, а на Windows 11 с включённым Smart App
Control запуск может быть заблокирован. Ссылка на проверку VirusTotal — в
описании каждого релиза.

Назначение — приватность, тестирование и работа с несколькими профилями.
Мошенничество, кардинг, обход банов и блокировок, доступ к чужим аккаунтам
запрещены — см. [AUP.md](AUP.md). Связь: https://t.me/Azaza_trololo. Основной текст — английский; при
расхождении действует он.

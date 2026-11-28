# Proqu Loader

Русская версия: [README.md](README.md)

**Proqu Loader** is a portable video downloader for Windows: a front-end
for [yt-dlp](https://github.com/yt-dlp/yt-dlp) with a PySide6 (Qt 6)
download queue, a bundled ffmpeg, cookie management, website login in a
browser (Microsoft Edge or the default browser), a built-in VPN (two
cores: sing-box and OpenFlux) and support for custom HTTP/HTTPS/SOCKS5-proxy.

Version **1.0.0** · © 2026 Proquror · distributed free of charge ·
third-party components — [THIRD_PARTY_NOTICES_EN.md](THIRD_PARTY_NOTICES_EN.md).

The build is portable: no installation; settings and queue data are
stored in the `data\` folder next to the executable.

<img width="1420" height="850" alt="pythonw_TmVdAu7cT1" src="https://github.com/user-attachments/assets/4cae0f06-b89e-4e44-bb11-e65b0e09d0c6" />

## What's new

### 1.0.0 — first public release

* Download queue: add multiple links at once, pause, stop and resume,
  edit the parameters of a row right in the queue (including while it is
  downloading), drag-and-drop, "Download all" and "Resume" buttons.
* Playlists: download the entire playlist, an individual video from a link,
  or an arbitrary range of playlist items.
* Formats: MP4/WEBM video with quality selection, audio extraction to
  MP3/WAV, covers, metadata, subtitles (languages are set with
  `--sub-langs`, default `ru,en`), "subtitles / thumbnails / metadata only"
  (no-video) modes, clips by timecodes, speed limit, parallel downloads.
* Website login: a sign-in window in a browser — Microsoft Edge, or
  the default browser if there is no Edge (a throwaway profile, login
  tracking via the DevTools protocol, seeding of the saved cookies —
  signing in without a password); cookie import from Firefox with a site
  picker, cookies from the clipboard; cookie file in Netscape format
  (`data\cookies.txt`).
* Built-in VPN — sing-box and OpenFlux cores — plus the "custom
  proxy" mode (http/https/socks5). Subscription profiles can contain
  only one profile link. "My servers" is a list of individual connection links.
  Subscriptions and connection links are supported: vless, vmess, trojan,
  hysteria2, shadowsocks, tuic, WireGuard, `openflux://`, sing-box JSON
  configs and WireGuard configs as text; autoconnect on startup and
  login windows through the VPN.
* If the audio track of a video fails, a second pass with a fallback
  audio source is started automatically (the retry threshold is
  configurable).
* Dark and light themes, Russian and English languages (on first launch —
  according to the system language), translations in separate
  `data\langs\*.json` files; on startup the program creates
  `data\langs\en.json` itself — a ready-made template for your own
  language.
* "About" in the gear menu: version, licenses, support the developer (QR
  code and a DonationAlerts link); the support window with the same QR
  code is shown once on first launch.
* Checking for and installing yt-dlp and built-in ffmpeg updates from
  the interface; VPN core updates.

## Features

| Section | What it does |
| --- | --- |
| Queue | Task list with progress, speed and status; pause, stop, resume, remove, edit parameters (also while downloading), drag rows |
| Links | The field accepts multiple links at once (separators: space, comma, semicolon or newline) |
| Playlists | "Playlist" / "All" / "Playlist items:" with a range or a list of item numbers |
| Item options | Video quality (MP4, WEBM), MP3/WAV audio, subtitles, covers, metadata, a clip by timecodes, speed limit, a fallback audio source if the server fails, "… only" modes |
| Cookies & login | `data\cookies.txt` (Netscape), import from Firefox with a site picker (search, "All" / "YouTube/Google only" / "Uncheck all" buttons), cookies from the clipboard, website login in a browser (Edge or the default browser, any site) |
| VPN | Profiles: several subscriptions (each updates by its own link) and "My servers" from individual connection links; location or "Auto (fastest server)", sing-box or OpenFlux core, custom proxy, autoconnect on startup, "Login windows through the VPN", core logs in `data\vpn\` |
| Appearance | Dark and light themes, frameless window with a custom title bar |
| Language | Russian and English are built in (first launch — according to the system language); more languages via files in `data\langs\`, the `en.json` template is created by the program on startup |
| About | Version, licenses, support the author: QR code and a DonationAlerts link (the support window — once on first launch) |
| Updates | yt-dlp (latest GitHub release), ffmpeg (the `imageio-ffmpeg` package via pip), VPN cores |

## System requirements

* 64-bit Windows (the build contains `ffmpeg-win-x86_64` and the x64 Qt
  build); the minimum supported Windows version has not been tested.
* Signing in to sites requires the installed Microsoft Edge or a default
  browser (Edge, Chrome, Opera, Brave, Vivaldi, Yandex Browser, Firefox);
  without the sign-in window, cookies can be imported from Firefox or from
  the clipboard.
* Importing cookies from Firefox requires an installed Firefox with a
  profile.
* Internet access: yt-dlp, ffmpeg and the VPN cores are downloaded by
  the program from GitHub and PyPI.

## Folder structure

```
Proqu-Loader.exe            launcher: runs runtime\pythonw.exe with src\main.py
README.md, README_EN.md     this file and the Russian version
THIRD_PARTY_NOTICES.md      third-party components (a Russian version is included)
LICENSE                     Proqu Loader license (English/Russian)
licenses\                   third-party license texts
                            (including Qt-THIRD-PARTY-LICENSES.md and Qt-THIRD-PARTY-NOTICES.md)
runtime\                    embedded Python 3.12 (embeddable) + libraries
  python312._pth            paths: Lib\site-packages and ..\src
  Lib\site-packages\        PySide6 6.9.1, shiboken6 6.9.1, imageio_ffmpeg 0.8.1
                            (with binaries\ffmpeg-win-x86_64-v9.0.2.exe inside),
                            pip 26.3, pywin32 312
src\                        program code (in the release: .pyd + entry stubs)
  main.py                   main window, queue, yt-dlp workers
  login_edge.py             login via browser (Edge or the default
                            browser) through the DevTools protocol
  proq.ico                  icon
  qframelesswindow\         frameless window (LGPLv3, zhiyiYo)
  vpn\                      VPN package: subs (subscription parsing), core (core
                            downloads), config (sing-box config), manager
                            (VpnService), net (HTTPS), ca-bundle.crt (Mozilla
                            certificate bundle, 118 certificates)
bin\                        yt-dlp.exe is included in the archive; VPN cores
                            (sing-box.exe, openflux.exe, openflux.flags.json)
                            are downloaded by the program itself
data\                       created on first launch
  settings.json             settings
  queue.json                queue
  cookies.txt               cookies (Netscape) — secret data, do not publish
  langs\<code>.json         translations
  vpn\                      state.json, servers.json, sing-box.json, core.log,
                            openflux.log — also the proxy password and the
                            subscription link
```

## How it works

1. **Downloading.** Each queue task runs in its own thread
   (`DownloadWorker`, `QThread`), which launches `bin\yt-dlp.exe` with a
   set of arguments and parses its output (progress, speed, title,
   files). The ffmpeg binary is taken from the `imageio_ffmpeg` package;
   its path is passed to yt-dlp. Subtitles, covers and metadata are
   fetched in separate passes (`prep → dl → post → meta → subs`).
2. **Cookies.** The `data\cookies.txt` file is passed to yt-dlp via
   `--cookies`. Cookie expiries are shown in the interface (a "until
   DD.MM.YYYY" note next to the cookie count — by the earliest expiry);
   expired cookies are discarded during the import from Firefox. When new
   cookies are written, the file is rebuilt: `#HttpOnly_…` lines are
   parsed as cookies rather than comments, and cookies without an expiration
   date are assigned the date 01.01.2038.
3. **Website login.** The "Sign in to a site…" button opens a separate
   process `login_edge.py`: a browser window (Edge, or the default
   browser) with a throwaway profile; the login is tracked via cookies
   through the Chrome DevTools Protocol, and the saved cookies are seeded
   into the profile before the site opens. The process serializes the
   session cookies to JSON and exits; the main application moves them into
   `cookies.txt`.
4. **VPN.** The `src\vpn` package parses the subscription (`subs`),
   downloads the core (`core`), builds a client config without TUN and
   without administrator rights (`config`), starts the core with a local
   mixed port `127.0.0.1:<port>` and watches the process (`manager`,
   watchdog). All yt-dlp calls and login windows receive this address in
   `--proxy`; when the VPN is enabled, it takes priority over the custom
   proxy.
5. **Updates.** yt-dlp: a GitHub API request for the latest release,
   downloading `yt-dlp.exe` into `bin\`. ffmpeg:
   `python -m pip install --upgrade imageio-ffmpeg` inside the embedded
   Python. VPN cores: the "Update core" button downloads the version
   pinned in `vpn\core.py` (`CORE_VERSION`, `OFX_VERSION`); in the
   packaged build these values are overridden by the `data\vpn\cores.json`
   file — the cores can be updated without rebuilding.

## Updating components manually

* **yt-dlp** — replace `bin\yt-dlp.exe` with the file from the
  [releases page](https://github.com/yt-dlp/yt-dlp/releases) or use the
  update button in the program.
* **ffmpeg** — in the program folder:
  `runtime\python.exe -m pip install --upgrade imageio-ffmpeg`
  (the program does the same from the interface).
* **VPN cores** — replace `bin\sing-box.exe` / `bin\openflux.exe`; which
  version the "Update core" button downloads is set by the default
  values in `vpn\core.py` and the `data\vpn\cores.json` file (format:
  `{"sing-box": "…", "openflux": "…"}`).

## Verifying authenticity

The official distribution channel is the Proqu Loader project's
GitHub Releases page; each release comes with a `SHA256SUMS.txt` file.
You can verify the archive in PowerShell:

```powershell
Get-FileHash .\Proqu-Loader-1.0.0-win64.zip -Algorithm SHA256
```

The hash must match the one listed in the release.
Any build with a hash that does not match the published checksum
is used at your own risk.

## Privacy

The download queue, links, cookies and settings are stored only locally
in `data\`. To operate, the program downloads yt-dlp, ffmpeg and the VPN
cores from GitHub and PyPI; it does not send the download history or
queue data anywhere. A VPN subscription is handled by its provider, not
by the developer.

## License

Proqu Loader is free, closed-source software.
No activation or license key is required. All rights to
the program's original materials belong to Proquror.

Unmodified copies of the original distribution may be freely
shared and redistributed free of charge, provided that its integrity
is preserved (all files, LICENSE, both Russian and English versions
of README and THIRD_PARTY_NOTICES, and the `licenses/` directory).

Repackaging, modifying, creating derivative versions,
selling the program, or including it in paid collections or products
without the author's written permission is prohibited, as is removing
or modifying copyright and authorship notices.

The name Proqu Loader, its logo, screenshots, original code,
and other original materials may not be used in third-party projects,
products, or their advertising, or presented as one's own work.

This restriction does not apply to references to Proqu Loader
for identification, reviews, criticism, and informational purposes,
provided that such references do not imply endorsement or affiliation
on the part of the author.

Third-party components are distributed under their respective licenses,
which take precedence with respect to those components:
- Components licensed under LGPL v3 (PySide6/Qt, shiboken6, qframelesswindow)
  may be replaced and modified by the user within the scope of the LGPLv3;
- Components licensed under LGPL-2.1 (adodbapi in pywin32; FFmpeg's embedded
  libraries — cairo, FriBidi, libgme, libssh, GnuTLS) and LGPL-2.0 (LAME and
  OpenAL in FFmpeg) — texts in `licenses/LGPL-2.1.txt` and
  `licenses/LGPL-2.0.txt`;
- FFmpeg and yt-dlp.exe are separate processes licensed under the GNU GPL
  and are not part of the program ([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md),
  English version [THIRD_PARTY_NOTICES_EN.md](THIRD_PARTY_NOTICES_EN.md);
  license texts are included in the distribution's `licenses/` directory).

The program is provided "as is", without any warranties.
Proqu Loader is not affiliated with YouTube, Google, or source websites;
the user is solely responsible for the downloaded content and compliance with
the terms of service of those websites.

The full license texts in Russian and English are available in [LICENSE](LICENSE).

## Contacts

proqu.loader@gmail.com

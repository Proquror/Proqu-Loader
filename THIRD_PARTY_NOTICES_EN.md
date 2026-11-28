# THIRD_PARTY_NOTICES

Russian version: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

The Proqu Loader build contains the third-party components listed below.
They are not part of Proqu Loader and are distributed under their own
licenses; for these components their license takes precedence over the
Proqu Loader license ([LICENSE](LICENSE)).

Versions and license texts were taken from package metadata
(`*.dist-info/METADATA`) and license files inside the build itself;
external information comes from the project pages given in parentheses.

## 1. Components included in the build

| Component | Version | License | Location in the build |
| --- | --- | --- | --- |
| Python | 3.12.10 | PSF License 2.0 | `runtime\` (python312.dll, python.exe, pythonw.exe) |
| Qt for Python (PySide6, PySide6_Essentials, PySide6_Addons) | 6.9.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only; used under LGPLv3; Qt's third-party code — under its own licenses (see `licenses\Qt-THIRD-PARTY-NOTICES.md`) | `runtime\Lib\site-packages\PySide6` |
| shiboken6 | 6.9.1 | same (LGPLv3) | `runtime\Lib\site-packages\shiboken6`, `PySide6\shiboken6.abi3.dll` |
| PySide6-Frameless-Window (qframelesswindow) | 0.8.2 | GNU LGPL v3 | `src\qframelesswindow\` (source code + LICENSE) |
| imageio-ffmpeg | 0.8.1 | BSD-2-Clause | `runtime\Lib\site-packages\imageio_ffmpeg` |
| FFmpeg (gyan.dev binary build, "essentials") | 9.0.2 | GPL-3.0-or-later; embedded libraries — incl. LGPL-2.1-or-later (cairo, FriBidi, libgme, libssh, GnuTLS) and LGPL-2.0 (LAME, OpenAL) | `imageio_ffmpeg\binaries\ffmpeg-win-x86_64-v9.0.2.exe` |
| yt-dlp (standalone `yt-dlp.exe`) | version at build time; updated by the program | GPL-3.0-or-later (PyInstaller bundle); the source code — The Unlicense | `bin\yt-dlp.exe` |
| pip | 26.3 | MIT (+ licenses of the vendored packages) | `runtime\Lib\site-packages\pip` |
| pywin32 | 312 | PSF-style licenses (the code in the build); in dist-info — texts of the package's other parts, incl. adodbapi (LGPL-2.1) | `win32\`, `pywin32_system32\`, `pythoncom.py` |
| ca-bundle.crt — Mozilla root certificate extract (118 roots) | snapshot of 2026-11-05 | MPL-2.0 (see 1.9) | `src\vpn\ca-bundle.crt` |
| MinGW-w64 runtime in the launcher | — | see 1.10 | `Proqu-Loader.exe` |
| OpenSSL (part of the Python runtime) | 3.0.16 | Apache-2.0 | `runtime\libcrypto-3.dll`, `runtime\libssl-3.dll` |
| libffi (part of the Python runtime) | 3.4.4 | MIT | `runtime\libffi-8.dll` |
| SQLite (part of the Python runtime) | 3.49.1 | public domain | `runtime\sqlite3.dll` |
| Mesa — software OpenGL (opengl32sw) | llvmpipe build | MIT | `PySide6\opengl32sw.dll` |

### 1.1. Python

The embedded Python 3.12.10 interpreter is distributed under the Python
Software Foundation license (PSF License 2.0). The license text is
already present in the build — `runtime\LICENSE.txt`; it is the
LICENSE.txt file from the official Python 3.12.10 distribution, matching
the `licenses\Python-3.12-LICENSE.txt` copy byte-for-byte. Along with the
interpreter, python.org ships separate DLLs: OpenSSL 3.0.16 (Apache-2.0,
section 1.12), libffi 3.4.4 (MIT, section 1.13) and SQLite 3.49.1
(public domain, section 1.14); the zlib, libexpat, libmpdec, bzip2 and
liblzma libraries are linked inside python312.dll and the standard
library `.pyd` modules and are distributed under permissive licenses
(the full list — https://docs.python.org/3/license.html).

### 1.2. Qt for Python (PySide6), shiboken6

Package metadata: `License: LGPL-3.0-only OR GPL-2.0-only OR
GPL-3.0-only`, homepage https://pyside.org; the Qt licensing page
describes the open edition (Qt Community Edition) as "Open-source
licenses without purchase — GPL / LGPL terms". PySide6 and shiboken6 are
used in Proqu Loader under the GNU Lesser General Public License version
3: they are shipped as separate files (DLLs and `.pyd`) in
`runtime\Lib\site-packages\PySide6` and `shiboken6` and can be replaced by
the user with a compatible version without modifying Proqu Loader. The
remark on the Qt page "Your software must be open to copy, modify, and
distribute" describes the GPL choice; with dynamic linking under LGPLv3
the proprietary code of Proqu Loader is permitted — it is enough to comply
with the LGPLv3 terms: keep the copyright notices, include the license
text and do not prevent replacement of the libraries. The remaining points
of the Qt Community Edition description (limited access to certain Qt
features, deferred updates) characterize The Qt Company's offering itself,
not the user's licensing obligations.

Verified against primary sources (2026-11-24): the PySide6,
PySide6-Essentials and PySide6-Addons wheels on PyPI — up to release
6.12.0 (2026-10-08) — are published with the same expression
`LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only`; the pyside-setup project
README: "PySide6 is available under both Open Source (LGPLv3 or GPLv2 or
GPLv3) and commercial license". The LICENSES directory of the qtbase
repository (https://github.com/qt/qtbase/tree/dev/LICENSES, dev branch)
contains LGPL-3.0-only, LGPL-2.1-or-later, GPL-2.0-only,
GPL-2.0-or-later, GPL-3.0-only, Qt-GPL-exception-1.0,
LicenseRef-Qt-Commercial and about 30 permissive licenses of third-party
code; in the LICENSES of the pyside-setup repository — GPL-2.0-only,
GPL-3.0-only, LGPL-3.0-only, LicenseRef-Qt-Commercial and
Qt-GPL-exception-1.0. Qt-GPL-exception-1.0 applies only when GPL is
chosen and does not affect the LGPLv3 scenario. Clarification: the
v6.9.1 release (tag v6.9.1) LICENSES contains no LGPL-2.1-or-later file;
in this build LGPL-2.1 is required not by Qt but by the libraries
statically linked into FFmpeg (section 1.5); the copy of the adodbapi
text (section 1.7) is attached for completeness — the adodbapi code itself
is not included in the build.

A limitation to keep in mind: according to the Qt Licensing document
(https://doc.qt.io/qt-6/licensing.html), in the open edition of Qt the
following modules are available only under GPLv3, without LGPL: Qt Canvas
Painter, Qt CoAP, Qt Graphs, Qt GRPC, Qt HTTP Server, Qt Lottie Animation,
Qt MQTT, Qt Network Authorization, Qt Qml Compiler, Qt Quick 3D,
Qt Quick 3D Physics, Qt Quick Timeline, Qt Virtual Keyboard, Qt Wayland
Compositor. Proqu Loader uses none of them and does not ship any: by import, the
code uses QtCore, QtGui, QtWidgets, QtSvg and QtXml; The `PySide6_Addons`
and `PySide6_Essentials` wheel metadata (dist-info) remains in `site-packages`;
the WebEngine files themselves are removed. The remaining Qt DLLs are available
under LGPLv3; there are no GPL-only libraries in the distribution. The build
contains 7 Qt6*.dll libraries (Core, Gui, Network, PrintSupport, Svg, Widgets, Xml)
and 17 plugins; the full list is `licenses\Qt-6.9.1-sources.txt`.
The third-party code linked into these DLLs and plugins (zlib, PCRE2, FreeType, HarfBuzz,
libpng, libjpeg-turbo, libtiff, libwebp etc.) is covered by the texts in
`licenses\Qt-LICENSES\`; the index is `licenses\Qt-THIRD-PARTY-NOTICES.md`.

The texts of LGPLv3, GPLv3 and GPLv2 are not shipped in the package
metadata (only `LicenseRef-Qt-Commercial.txt`), so they are attached to
the build separately — `licenses\LGPL-3.0.txt`, `licenses\GPLv3.txt` and
`licenses\GPLv2.txt`. The LGPL-2.1 text (`licenses\LGPL-2.1.txt`) is kept
in the build: it is required by the libraries statically linked into
FFmpeg (section 1.5), not by Qt; the adodbapi copy (section 1.7) is
optional.

### 1.3. PySide6-Frameless-Window (qframelesswindow)

Copyright (c) 2021 zhiyiYo. Licensed under the GNU LGPL v3; the full
license text is in `src\qframelesswindow\LICENSE`, the source code is
shipped unmodified. Homepage:
https://github.com/zhiyiYo/PyQt-Frameless-Window.

### 1.4. imageio-ffmpeg

imageio-ffmpeg 0.8.1, https://github.com/imageio/imageio-ffmpeg.

imageio-ffmpeg is a thin BSD wrapper whose Windows wheel deliberately
puts the ffmpeg binary into `imageio_ffmpeg\binaries\` (the package's
`binaries/README.md`: "Exes are dropped here by `invoke
get-ffmpeg-binary`"); the binary itself is taken from the gyan.dev page —
the imageio-ffmpeg repository's `tools/download_ffmpeg.py` says
"windows-x86_64 https://github.com/GyanD/codexffmpeg (release mirror
of https://www.gyan.dev/ffmpeg/builds/, essentials)". So there is exactly
ONE ffmpeg in the build: the file in `imageio_ffmpeg\binaries` IS the
gyan.dev build, and `imageio_ffmpeg-0.8.1.dist-info` is the metadata of
the same package, not a second ffmpeg. There is no separate `ffmpeg.exe`
in the build; the program finds the built-in ffmpeg via
`imageio_ffmpeg.get_ffmpeg_exe()` (`find_ffmpeg()` in `src\main.py`,
with a fallback to an external `ffmpeg.exe` from `bin\`/PATH) and passes
it to yt-dlp with `--ffmpeg-location`. Updating ffmpeg means updating
the imageio-ffmpeg pip package.

License text from `imageio_ffmpeg-0.8.1.dist-info/licenses/LICENSE`:

```
BSD 2-Clause License

Copyright (c) 2019-2025, imageio
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### 1.5. FFmpeg (binary build)

The file `imageio_ffmpeg\binaries\ffmpeg-win-x86_64-v9.0.2.exe`
(105.4 MB = 100.5 MiB) — the only ffmpeg in the build (see the note in
section 1.4) — is not an LGPL build but **GPLv3+**. In the binary itself:
`FFmpeg version 9.0.2-essentials_build-www.gyan.dev`, `license: GPL
version 3 or later` (and the same for every library: libavcodec,
libavformat, libavfilter, libavdevice, libswscale, libswresample,
libavutil); build configuration:
`--enable-gpl --enable-version3 --enable-static --disable-w32threads --disable-autodetect`
(and then `--enable-cairo --enable-fontconfig --enable-iconv --enable-gnutls
--enable-libxml2 --enable-libx264 …`).
Builds page: https://www.gyan.dev/ffmpeg/builds/ — "All builds are
64-bit, static and licensed as GPLv3"; for every version it also provides
"source code @ github" links (the FFmpeg sources from which the binaries
are built).

ffmpeg is launched by yt-dlp as a separate process and is not linked with
the Proqu Loader code (this is an aggregate within the meaning of
section 5 of the GPLv3), so the GPL license does not extend to Proqu
Loader. However, when distributing the ffmpeg binary one must:
(1) include the text of the GPLv3; (2) provide access to the corresponding
source code — either by a link to the sources given on the gyan.dev
builds page, or by a self-published archive of the sources, or by a
written offer to send them (sections 6(d)–(e) of the GPLv3). The GPLv3
text (`licenses\GPLv3.txt`) and the source reference for the 9.0.2
build (`licenses\ffmpeg-sources.txt`) are attached to the build.

Apart from GPLv3, the binary statically embeds libraries under
LGPL-2.1-or-later (cairo 1.18.5, FriBidi 1.0.16, Game Music Emu 0.6.6,
libssh 0.12.2, GnuTLS 3.8.13) and LGPL-2.0 (LAME 3.100 — LGPL-2.0-only,
OpenAL Soft 1.25.2 — LGPL-2.0-or-later). The LGPL-2.1 and LGPL-2.0 texts
must be present in the distribution: `licenses\LGPL-2.1.txt` and
`licenses\LGPL-2.0.txt`. The full list of the embedded libraries with
versions and source addresses is `licenses\ffmpeg-libs-notices.txt`.

### 1.6. pip

pip 26.3, MIT. Copyright (c) 2008-present The pip developers (see
AUTHORS.txt file). pip vendors third-party packages (cachecontrol,
certifi, distlib, distro, idna, msgpack, packaging, pkg_resources,
platformdirs, pygments, pyproject_hooks, requests, resolvelib, rich,
tomli, tomli_w, truststore, urllib3) under Apache-2.0, BSD, MIT, MPL-2.0
and other licenses; their texts are located in
`runtime\Lib\site-packages\pip-26.3.dist-info\licenses\` and are shipped
with the build.

### 1.7. pywin32

pywin32 312, metadata: `License: PSF`. Author — Mark Hammond (et al).
The parts actually used by Proqu Loader and qframelesswindow: `win32`
(win32api, win32con, win32gui, win32print; License.txt: "Copyright (c)
1994-2008, Mark Hammond" — a permissive PSF-style license that prohibits
using the authors' names for advertising) and `pywin32_system32`
(pywintypes312.dll is required by all win32*.pyd; pythoncom312.dll and
`pythoncom.py` are shipped but not used by the Proqu Loader code — there
is no COM part in the build). Only these parts are present in the kit's
runtime\: `win32\` in its entirety, `pywin32_system32\` and
`pythoncom.py`; the license texts are in
`runtime\Lib\site-packages\pywin32-312.dist-info\licenses\`. The
package's system DLLs (`pythoncom312.dll`, `pywintypes312.dll`) are
located in `pywin32_system32\`, with copies in the `runtime\` root.

Separately: the full pywin32 installation contains `adodbapi` (GNU LGPL
version 2.1), but its code is ABSENT from the Proqu Loader build —
runtime\ contains only the parts listed above; of adodbapi only the
license text in the metadata remains
(`runtime\Lib\site-packages\pywin32-312.dist-info\licenses\adodbapi\license.txt`,
a copy is `licenses\pywin32-adodbapi-LGPL-2.1.txt`; step 0c of
build_release.ps1 fills it in automatically). The LGPL-2.1 text
(`licenses\LGPL-2.1.txt`) is required in the build for a different
reason — the LGPL-2.1-or-later libraries statically linked into FFmpeg
(section 1.5); the adodbapi text copy is optional, kept for completeness.

### 1.8. Microsoft Visual C++ Runtime

`vcruntime140*.dll` and `msvcp140*.dll` (in `runtime\` — from the
python.org distribution, in `PySide6\` — from the Qt wheels) — Microsoft
Visual Studio redistributable runtime libraries; used under Microsoft's
terms for the redistribution of applications, without a separate license
text.

### 1.9. ca-bundle.crt

The file `src\vpn\ca-bundle.crt` is a fresh extract of the Mozilla root
certificates in PEM format from https://curl.se/ca/cacert.pem (the curl
project maintains it from Mozilla's NSS store,
https://curl.se/docs/caextract.html). The file header records the snapshot
date: "Certificate data from Mozilla as of: Thu Nov 5 04:12:01 2026 GMT",
118 root certificates. The source data is distributed by Mozilla under
MPL-2.0; the MPL-2.0 text is attached to the build —
`licenses\MPL-2.0.txt`. To update the file, simply download a fresh
extract from the same page and replace it.

The file from earlier builds was an old anonymous snapshot (148 roots, of
which 40 had been removed by Mozilla from the store by 2026) — replaced
on 2026-11-24.

### 1.10. MinGW-w64 runtime in the launcher

`Proqu-Loader.exe` was built with MinGW-w64 tools (the file contains the
strings `Mingw-w64 runtime failure:`, `runtime error %d`); the MinGW-w64
runtime, and possibly libgcc, is statically linked with it. The MinGW-w64
runtime license text is taken from the project sources
(https://www.mingw-w64.org, the COPYING / DISCLAIMER files in the
mingw-w64-headers directory) and attached to the build:
`licenses\MinGW-w64-COPYING.txt` and `licenses\MinGW-w64-DISCLAIMER.txt`.
In case the launcher was compiled with libgcc/libstdc++ (that is GPLv3
with the GCC Runtime Library Exception), the text of the exception is
attached too — `licenses\GCC-Runtime-Library-Exception-3.1.txt`.

### 1.11. yt-dlp

The standard standalone binary `yt-dlp.exe`
(https://github.com/yt-dlp/yt-dlp) is located in the build's `bin\` and is
launched as a separate process; the program updates it from the project's
GitHub Releases (version 2026.11.23, identified from
strings inside the binary). GPL-3.0-or-later (PyInstaller bundle);
the yt-dlp source code itself is dedicated to the public domain (The Unlicense).

License of the executable: yt-dlp.exe is a PyInstaller onefile build
(bundling Python, the PyInstaller bootloader and third-party code).
The yt-dlp source code is dedicated to the public domain (The
Unlicense); however, per the project's README (RELEASE FILES section),
the executable includes GPLv3+ licensed code and the combined work is
licensed under GPL-3.0-or-later.

Distribution requirements (GPLv3, sections 6(c)–(e)) are met: the
license text — licenses\GPLv3.txt; access to the corresponding sources
— licenses\yt-dlp-sources.txt (yt-dlp source on GitHub at the current
version tag; the project's THIRD_PARTY_LICENSES.txt; PyInstaller;
CPython).

The yt-dlp.exe license does not extend to the Proqu Loader code: the
binary runs as a separate process and is not linked with the program
(mere aggregation). The Unlicense text (license of the yt-dlp source
code): licenses\Unlicense.txt.

### 1.12. OpenSSL

`runtime\libcrypto-3.dll` and `runtime\libssl-3.dll` — OpenSSL 3.0.16
("OpenSSL 3.0.16 11 Feb 2025", the version is taken from strings inside
the DLLs), shipped as part of the Python 3.12.10 Windows binaries from
python.org and used by the `_ssl` and `_hashlib` modules. Starting with
OpenSSL 3.x the library is distributed under the Apache License 2.0 only
(there is no NOTICE file for 3.0). The Apache-2.0 text is attached to the
build — `licenses\Apache-2.0.txt`; sources —
https://www.openssl.org/source/ (version 3.0.16).

### 1.13. libffi

`runtime\libffi-8.dll` — libffi 3.4.4 (in the DLL: "LibFFI for Python
(libffi-3.4.4)"), the build shipped by python.org with the Windows
Python binaries; used by the `_ctypes` module. MIT license: the text is
`licenses/libffi-MIT.txt`; sources — https://github.com/libffi/libffi.

### 1.14. SQLite

`runtime\sqlite3.dll` — SQLite 3.49.1 (in the DLL: "3.49.1.0", build
"Release_v3.12.10_20250408.0" — built together with Python 3.12.10);
used by the `_sqlite3` module. SQLite is public domain: "Anyone is free
to copy, modify, publish, use, compile, sell, or distribute the original
SQLite code, either in source code form or as a compiled binary, for any
purpose, commercial or non-commercial, and by any means"
(https://www.sqlite.org/copyright.html). No separate license text is
required for distribution; a reference note is
`licenses/SQLite-public-domain.txt`.

### 1.15. Mesa (software OpenGL in PySide6)

`runtime\Lib\site-packages\PySide6\opengl32sw.dll` — a Mesa (llvmpipe)
build, the software OpenGL rasterizer that Qt ships in its Windows
packages as a fallback when there is no hardware OpenGL. Qt attribution:
"The llvmpipe software renderer allows running of OpenGL applications
without any hardware / driver support. Shipped as part of the binary
packages for Windows" (https://doc.qt.io/qt-6/qt-attribution-llvmpipe.html);
"opengl32sw.dll is a build of Mesa llvmpipe and has never been the part
of Qt itself" (Qt forum). The Mesa core is MIT-licensed: the text is
`licenses/Mesa-MIT.txt`; component license information —
https://docs.mesa3d.org/license.html.

## 2. Components downloaded by the program at runtime (not included in the build)

| Component | Version pinned in the code | License | Source |
| --- | --- | --- | --- |
| sing-box | 1.14.4 (`CORE_VERSION` in `vpn/core.py`) | GPL-3.0-or-later + a ban on derivative works using the project name without the author's consent (see 2.1) | https://github.com/SagerNet/sing-box |
| OpenFlux | 0.17.1 (`OFX_VERSION` in `vpn/core.py`) | GPL-3.0-or-later (repository: "GNU General Public License v3.0 or later", LICENSE and NOTICE files) | https://github.com/p1neappleXpress/OpenFlux |

These programs are launched by Proqu Loader as separate processes at
`127.0.0.1:<port>`; their code is not linked with the Proqu Loader code.
The user downloads them directly from GitHub by a command from the
interface, so Proqu Loader does not distribute them and bears none of the
distributor's obligations; the licenses are located in the projects'
repositories. The additional clause of the sing-box license about the name
applies only to derivative works of sing-box itself; Proqu Loader does not
modify or distribute the core, so the clause does not apply to it.

### 2.1. sing-box

Text of the LICENSE file from the repository (provided by the build owner):

```
Copyright (C) 2022 by nekohasekai <contact-sagernet@sekai.icu>

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program. If not, see <http://www.gnu.org/licenses/>.

In addition, no derivative work may use the name or imply association
with this application without prior consent.
```

The wording "either version 3 of the License, or (at your option) any
later version" means GPL-3.0-or-later. The last paragraph is an additional
condition on top of the GPL: derivative works of sing-box may not use the
name "sing-box" or imply association with it without the author's prior
consent.

## 3. License texts in the distribution

The build already contains: Python's `LICENSE.txt`
(`runtime\LICENSE.txt`), the qframelesswindow LICENSE
(`src\qframelesswindow\LICENSE`), the imageio-ffmpeg BSD-2 text
(`imageio_ffmpeg-0.8.1.dist-info\licenses\LICENSE`), the licenses of
pip and its vendored packages (`pip-26.3.dist-info\licenses\`), and the
pywin32 licenses (`pywin32-312.dist-info\licenses\`). The remaining
texts required by the licenses are attached to the archive in the
`licenses\` folder in its root:

1. The texts of the GNU LGPL v3, GNU GPL v3 and GNU GPL v2 — for
   PySide6, shiboken6 and qframelesswindow (the wheel metadata contains
   only `LicenseRef-Qt-Commercial.txt`, https://www.gnu.org/licenses/).
   The GPLv2 text is attached because the PySide6 license expression
   includes GPL-2.0-only.
2. The GPLv3 text and a source code reference for the ffmpeg binary
   (https://www.gyan.dev/ffmpeg/builds/, the "source code @ github"
   section).
3. The Apache-2.0 text — for OpenSSL (`runtime\libcrypto-3.dll`,
   `runtime\libssl-3.dll`).
4. The MIT texts — for libffi (`runtime\libffi-8.dll`) and Mesa
   (`PySide6\opengl32sw.dll`).
5. The MinGW-w64 runtime license text (and the GCC Runtime Library
   Exception if libgcc is used) — for the launcher.
6. The MPL-2.0 text — for `ca-bundle.crt` (Mozilla root certificate
   extract, https://curl.se/ca/cacert.pem).
7. The GNU LGPL v2.1 text — for the FFmpeg libraries under
   LGPL-2.1-or-later (cairo, FriBidi, libgme, libssh, GnuTLS). This is a
   standalone requirement.
8. The GNU LGPL v2.0 text — for the FFmpeg libraries LAME 3.100
   (LGPL-2.0-only) and OpenAL Soft 1.25.2 (LGPL-2.0-or-later).
9. Optional: the SQLite public-domain note (no license text is
   required).

No text required: SQLite (public domain, section 1.14) and the MSVC
libraries `vcruntime140*.dll`/`msvcp140*.dll` (Microsoft's terms for
application distributions, section 1.8).

The license texts of the third-party code linked into the Qt DLLs and
plugins (zlib, PCRE2, FreeType, HarfBuzz, libpng, libjpeg-turbo, libtiff,
libwebp etc.) are collected in `licenses\Qt-LICENSES\`; the index is
`licenses\Qt-THIRD-PARTY-NOTICES.md`.

All these texts are collected in the [`licenses/`](licenses/) folder: in
the release archive it is located in the root, next to this file; the
public repository of the project contains the same folder. Item mapping:

1 → `licenses/LGPL-3.0.txt`, `licenses/GPLv3.txt`, `licenses/GPLv2.txt`;
2 → `licenses/GPLv3.txt` + `licenses/ffmpeg-sources.txt` +
    `licenses/ffmpeg-libs-notices.txt` (source code references for the
    ffmpeg 9.0.2 gyan.dev build and the list of the embedded libraries);
3 → `licenses/Apache-2.0.txt`;
4 → `licenses/libffi-MIT.txt`, `licenses/Mesa-MIT.txt`;
5 → `licenses/MinGW-w64-COPYING.txt`, `licenses/MinGW-w64-DISCLAIMER.txt`,
    `licenses/GCC-Runtime-Library-Exception-3.1.txt`;
6 → `licenses/MPL-2.0.txt`;
7 → `licenses/LGPL-2.1.txt` (+ the optional copy
    `licenses/pywin32-adodbapi-LGPL-2.1.txt`);
8 → `licenses/LGPL-2.0.txt`;
9 → `licenses/SQLite-public-domain.txt`.

`licenses/Python-3.12-LICENSE.txt` is a copy of the `runtime\LICENSE.txt`
already present in the build (a duplicate kept so the folder is complete).

The license texts are taken from primary sources: python.org, the FFmpeg
and qt/qtbase repositories (including the LICENSES of the qtbase,
qtimageformats and qtsvg modules), mingw-w64, apache.org, libffi,
Mesa (docs/license.rst + the Qt attribution for llvmpipe), sqlite.org,
SPDX; the GPL-3.0 text was verified against two independent mirrors and
matches byte-for-byte; the OpenSSL/libffi/SQLite/Mesa versions were
verified from strings inside the DLLs of the build (2026-11-28). The
LGPL-2.1 and LGPL-2.0 texts were verified against the canonical GNU
texts; LGPL-2.1 is required for the FFmpeg libraries, LGPL-2.0 — for LAME
and OpenAL.

Links to the `licenses\` folder are in place in the README and in this
file.

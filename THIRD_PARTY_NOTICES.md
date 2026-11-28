# THIRD_PARTY_NOTICES

English version: [THIRD_PARTY_NOTICES_EN.md](THIRD_PARTY_NOTICES_EN.md)

В сборке Proqu Loader содержатся перечисленные ниже сторонние
компоненты. Они не являются частью Proqu Loader и распространяются по
своим лицензиям; для этих компонентов их лицензия имеет приоритет над
лицензией Proqu Loader ([LICENSE](LICENSE)).

Версии и тексты взяты из метаданных (`*.dist-info/METADATA`) и файлов
лицензий внутри самой сборки; внешние сведения — со страниц проектов,
указанных в скобках.

## 1. Компоненты, входящие в сборку

| Компонент | Версия | Лицензия | Где в сборке |
| --- | --- | --- | --- |
| Python | 3.12.10 | PSF License 2.0 | `runtime\` (python312.dll, python.exe, pythonw.exe) |
| Qt for Python (PySide6, PySide6_Essentials, PySide6_Addons) | 6.9.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only; используется по LGPLv3; сторонний код Qt — по своим лицензиям (см. `licenses\Qt-THIRD-PARTY-NOTICES.md`) | `runtime\Lib\site-packages\PySide6` |
| shiboken6 | 6.9.1 | то же (LGPLv3) | `runtime\Lib\site-packages\shiboken6`, `PySide6\shiboken6.abi3.dll` |
| PySide6-Frameless-Window (qframelesswindow) | 0.8.2 | GNU LGPL v3 | `src\qframelesswindow\` (исходный код + LICENSE) |
| imageio-ffmpeg | 0.8.1 | BSD-2-Clause | `runtime\Lib\site-packages\imageio_ffmpeg` |
| FFmpeg (бинарная сборка gyan.dev, «essentials») | 9.0.2 | GPL-3.0-or-later; встроенные библиотеки — в т.ч. LGPL-2.1-or-later (cairo, FriBidi, libgme, libssh, GnuTLS) и LGPL-2.0 (LAME, OpenAL) | `imageio_ffmpeg\binaries\ffmpeg-win-x86_64-v9.0.2.exe` |
| yt-dlp (standalone `yt-dlp.exe`) | версия на момент сборки; обновляется программой | GPL-3.0-or-later (PyInstaller-бандл); исходный код — The Unlicense | `bin\yt-dlp.exe` |
| pip | 26.3 | MIT (+ лицензии встроенных пакетов) | `runtime\Lib\site-packages\pip` |
| pywin32 | 312 | PSF-подобные лицензии (код в сборке); в dist-info — тексты остальных частей пакета, в т.ч. adodbapi (LGPL-2.1) | `win32\`, `pywin32_system32\`, `pythoncom.py` |
| ca-bundle.crt — выжимка корневых сертификатов Mozilla (118 корней) | снимок от 05.11.2026 | MPL-2.0 (см. п. 1.9) | `src\vpn\ca-bundle.crt` |
| Среда времени выполнения MinGW-w64 в лаунчере | — | см. п. 1.10 | `Proqu-Loader.exe` |
| OpenSSL (в поставке runtime Python) | 3.0.16 | Apache-2.0 | `runtime\libcrypto-3.dll`, `runtime\libssl-3.dll` |
| libffi (в поставке runtime Python) | 3.4.4 | MIT | `runtime\libffi-8.dll` |
| SQLite (в поставке runtime Python) | 3.49.1 | общественное достояние | `runtime\sqlite3.dll` |
| Mesa — программный OpenGL (opengl32sw) | сборка llvmpipe | MIT | `PySide6\opengl32sw.dll` |

### 1.1. Python

Встроенный интерпретатор Python 3.12.10 распространяется по лицензии
Python Software Foundation (PSF License 2.0). Текст лицензии уже есть
в сборке — `runtime\LICENSE.txt`; это LICENSE.txt из официальной
поставки Python 3.12.10, байт-в-байт совпадающий с копией
`licenses\Python-3.12-LICENSE.txt`. Вместе с
интерпретатором python.org поставляет отдельные DLL: OpenSSL 3.0.16
(Apache-2.0, п. 1.12), libffi 3.4.4 (MIT, п. 1.13) и SQLite 3.49.1
(общественное достояние, п. 1.14); библиотеки zlib, libexpat, libmpdec,
bzip2 и liblzma скомпонованы внутри python312.dll и .pyd-модулей
стандартной библиотеки и распространяются по пермиссивным лицензиям
(полный перечень — https://docs.python.org/3/license.html).

### 1.2. Qt for Python (PySide6), shiboken6

Метаданные пакетов: `License: LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only`,
домашняя страница https://pyside.org; страница лицензий Qt описывает
открытую редакцию (Qt Community Edition) как «Open-source licenses
without purchase — GPL / LGPL terms». PySide6 и shiboken6 используются
в Proqu Loader по GNU Lesser General Public License версии 3: они
поставляются отдельными файлами (DLL и `.pyd`) в
`runtime\Lib\site-packages\PySide6` и `shiboken6` и могут быть заменены
пользователем на совместимую версию без изменения Proqu Loader.
Замечание со страницы Qt «Your software must be open to copy, modify,
and distribute» описывает выбор GPL; при динамической линковке по
LGPLv3 проприетарный код Proqu Loader допустим — достаточно соблюдать
условия LGPLv3: сохранять уведомления об авторских правах, приложить
текст лицензии и не препятствовать замене библиотек. Остальные пункты
описания Qt Community Edition (ограниченный доступ к отдельным
возможностям Qt, отложенные обновления) характеризуют само предложение
The Qt Company, а не лицензионные обязанности пользователя.

Проверено по первоисточникам (24.11.2026): колёса PySide6,
PySide6-Essentials и PySide6-Addons на PyPI — вплоть до выпуска 6.12.0
(08.10.2026) — публикуются с тем же выражением
`LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only`; README проекта
pyside-setup: «PySide6 is available under both Open Source (LGPLv3 or
GPLv2 or GPLv3) and commercial license». Каталог LICENSES ветки dev
репозитория qtbase (https://github.com/qt/qtbase/tree/dev/LICENSES)
содержит LGPL-3.0-only, LGPL-2.1-or-later, GPL-2.0-only,
GPL-2.0-or-later, GPL-3.0-only, Qt-GPL-exception-1.0,
LicenseRef-Qt-Commercial и около 30 пермиссивных лицензий стороннего
кода; в LICENSES репозитория pyside-setup — GPL-2.0-only,
GPL-3.0-only, LGPL-3.0-only, LicenseRef-Qt-Commercial и
Qt-GPL-exception-1.0 действует только при выборе
GPL и на сценарий LGPLv3 не влияет. Уточнение: в выпуске 6.9.1 (тег
v6.9.1) файла LGPL-2.1-or-later в LICENSES нет; для этой сборки LGPL-2.1
требуется не Qt, а статически влинкованные библиотеки FFmpeg (п. 1.5);
копия текста adodbapi (п. 1.7) прилагается для полноты — сам код adodbapi
в сборку не входит.

Ограничение, которое нужно учитывать: по документу Qt Licensing
(https://doc.qt.io/qt-6/licensing.html) в открытой редакции Qt 14
модулей доступны только по GPLv3, без LGPL: Qt Canvas Painter, Qt CoAP,
Qt Graphs, Qt GRPC, Qt HTTP Server, Qt Lottie Animation, Qt MQTT,
Qt Network Authorization, Qt Qml Compiler, Qt Quick 3D, Qt Quick 3D
Physics, Qt Quick Timeline, Qt Virtual Keyboard, Qt Wayland Compositor.
Proqu Loader ни один из них не использует и в сборке не содержит:
по import в коде задействованы QtCore, QtGui, QtWidgets, QtSvg и QtXml;
Метаданные колёс  `PySide6_Addons` и `PySide6_Essentials` (dist-info)
остаются в `site-packages`; сами файлы WebEngine удалены.
Оставшиеся DLL Qt доступны по LGPLv3; GPL-only-библиотек в поставке нет.
В сборке 7 DLL Qt6*.dll (Core, Gui, Network, PrintSupport, Svg, Widgets, Xml)
и 17 плагинов; полный перечень — `licenses\Qt-6.9.1-sources.txt`. Сторонний
код, влинкованный в эти DLL и плагины (zlib, PCRE2, FreeType, HarfBuzz,
libpng, libjpeg-turbo, libtiff, libwebp и др.), покрыт текстами в
`licenses\Qt-LICENSES\`; индекс — `licenses\Qt-THIRD-PARTY-NOTICES.md`.

Текст LGPLv3, GPLv3 и GPLv2 в метаданных пакетов не поставляется (только
`LicenseRef-Qt-Commercial.txt`), поэтому тексты приложены к сборке
отдельно — `licenses\LGPL-3.0.txt`, `licenses\GPLv3.txt` и
`licenses\GPLv2.txt`. Текст LGPL-2.1 (`licenses\LGPL-2.1.txt`) в поставке
сохраняется: он нужен pywin32/adodbapi и библиотекам FFmpeg, а не Qt.

### 1.3. PySide6-Frameless-Window (qframelesswindow)

Copyright (c) 2021 zhiyiYo. Licensed under the GNU LGPL v3; полный текст
лицензии — в файле `src\qframelesswindow\LICENSE`, исходный код
поставляется в неизменённом виде. Домашняя страница:
https://github.com/zhiyiYo/PyQt-Frameless-Window.

### 1.4. imageio-ffmpeg

imageio-ffmpeg 0.8.1, https://github.com/imageio/imageio-ffmpeg.

imageio-ffmpeg — это тонкая BSD-обёртка, чьё Windows-колесо специально
кладёт бинарник ffmpeg в `imageio_ffmpeg\binaries\` (файл
`binaries/README.md` пакета: «Exes are dropped here by `invoke
get-ffmpeg-binary`»), а сам бинарник проект берёт со страницы gyan.dev:
в `tools/download_ffmpeg.py` репозитория imageio-ffmpeg указано
«windows-x86_64 https://github.com/GyanD/codexffmpeg (release mirror
of https://www.gyan.dev/ffmpeg/builds/, essentials)». Поэтому ffmpeg
в сборке ОДИН: файл в `imageio_ffmpeg\binaries` и есть сборка gyan.dev,
а `imageio_ffmpeg-0.8.1.dist-info` — метаданные того же пакета, а не
второй ffmpeg. Отдельного `ffmpeg.exe` в сборке нет; программа находит
встроенный ffmpeg функцией `imageio_ffmpeg.get_ffmpeg_exe()`
(`find_ffmpeg()` в `src\main.py`, с фолбэком на внешний `ffmpeg.exe`
из `bin\`/PATH) и передаёт его yt-dlp параметром `--ffmpeg-location`.
Обновление ffmpeg — это обновление pip-пакета imageio-ffmpeg.

Текст лицензии из `imageio_ffmpeg-0.8.1.dist-info/licenses/LICENSE`:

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

### 1.5. FFmpeg (бинарная сборка)

Файл `imageio_ffmpeg\binaries\ffmpeg-win-x86_64-v9.0.2.exe`
(105,4 МБ = 100,5 МиБ) — единственный ffmpeg в сборке (см. пояснение
в п. 1.4) — не LGPL-сборка, а **GPLv3+**. В самом бинарнике: `FFmpeg
version 9.0.2-essentials_build-www.gyan.dev`, `license: GPL version 3
or later` (и то же для каждой библиотеки: libavcodec, libavformat,
libavfilter, libavdevice, libswscale, libswresample, libavutil);
конфигурация сборки:
`--enable-gpl --enable-version3 --enable-static --disable-w32threads --disable-autodetect`
(далее `--enable-cairo --enable-fontconfig --enable-iconv --enable-gnutls
--enable-libxml2 --enable-libx264 …`).
Страница сборок: https://www.gyan.dev/ffmpeg/builds/ — «All builds are
64-bit, static and licensed as GPLv3»; для каждой версии там же выложены
ссылки «source code @ github» (исходники FFmpeg, из которых собраны
бинарники).

ffmpeg запускается yt-dlp как отдельный процесс и не связан с кодом
Proqu Loader (это агрегат по смыслу п. 5 GPLv3), поэтому лицензия GPL
не распространяется на Proqu Loader. Однако при распространении
бинарника ffmpeg нужно: (1) приложить текст GPLv3; (2) предоставить
доступ к соответствующему исходному коду — ссылкой на исходники,
указанные на странице сборки gyan.dev, либо самостоятельно выложенным
архивом исходников, либо письменным предложением выслать их (пп. 6(d)–(e)
GPLv3). К сборке приложены текст GPLv3 (`licenses\GPLv3.txt`) и
указание на исходники сборки 9.0.2 (`licenses\ffmpeg-sources.txt`).

Помимо GPLv3, в бинарник статически влинкованы библиотеки под
LGPL-2.1-or-later (cairo 1.18.5, FriBidi 1.0.16, Game Music Emu 0.6.6,
libssh 0.12.2, GnuTLS 3.8.13) и LGPL-2.0 (LAME 3.100 — LGPL-2.0-only,
OpenAL Soft 1.25.2 — LGPL-2.0-or-later). Для них в поставке должны быть
тексты LGPL-2.1 и LGPL-2.0: `licenses\LGPL-2.1.txt` и
`licenses\LGPL-2.0.txt`. Полный перечень встроенных библиотек с версиями
и адресами исходников — `licenses\ffmpeg-libs-notices.txt`.

### 1.6. pip

pip 26.3, MIT. Copyright (c) 2008-present The pip developers (see
AUTHORS.txt file). В pip встроены сторонние пакеты (cachecontrol,
certifi, distlib, distro, idna, msgpack, packaging, pkg_resources,
platformdirs, pygments, pyproject_hooks, requests, resolvelib, rich,
tomli, tomli_w, truststore, urllib3) под лицензиями Apache-2.0, BSD,
MIT, MPL-2.0 и др.; их тексты лежат в
`runtime\Lib\site-packages\pip-26.3.dist-info\licenses\` и поставляются
вместе со сборкой.

### 1.7. pywin32

pywin32 312, метаданные: `License: PSF`. Автор — Mark Hammond (et al).
Части, реально используемые Proqu Loader и qframelesswindow: `win32`
(win32api, win32con, win32gui, win32print; License.txt: «Copyright (c)
1994-2008, Mark Hammond» — разрешительная лицензия в стиле PSF с запретом
использовать имена авторов в рекламе) и `pywin32_system32`
(pywintypes312.dll нужна всем win32*.pyd; pythoncom312.dll и
`pythoncom.py` поставляются, но кодом Proqu Loader не используются —
COM-части в сборке нет). В runtime\ комплекта входят только эти части:
`win32\` целиком, `pywin32_system32\` и `pythoncom.py`; тексты
лицензий — в
`runtime\Lib\site-packages\pywin32-312.dist-info\licenses\`.
Сами системные DLL пакета (`pythoncom312.dll`, `pywintypes312.dll`)
лежат в `pywin32_system32\`, их копии — в корне `runtime\`.

Отдельно: в полной установке pywin32 есть `adodbapi` (GNU LGPL версии
2.1), но в сборке Proqu Loader его код ОТСУТСТВУЕТ — runtime\ содержит
только перечисленные выше части; от adodbapi остаётся только текст
лицензии в метаданных
(`runtime\Lib\site-packages\pywin32-312.dist-info\licenses\adodbapi\license.txt`,
копия — `licenses\pywin32-adodbapi-LGPL-2.1.txt`; шаг 0c build_release.ps1
заполняет её автоматически). Текст LGPL-2.1 (`licenses\LGPL-2.1.txt`)
обязателен в сборке по другой причине — статически влинкованные
LGPL-2.1-or-later библиотеки FFmpeg (п. 1.5); копия текста adodbapi —
необязательная, для полноты.

### 1.8. Microsoft Visual C++ Runtime

`vcruntime140*.dll` и `msvcp140*.dll` (в `runtime\` — из поставки
python.org, в `PySide6\` — из колёс Qt) — распространяемые библиотеки
времени выполнения Microsoft Visual Studio; используются по условиям
Microsoft для распространения приложений без приложения отдельного
текста лицензии.

### 1.9. ca-bundle.crt

Файл `src\vpn\ca-bundle.crt` — свежая выжимка корневых сертификатов
Mozilla в формате PEM с https://curl.se/ca/cacert.pem (проект curl
ведёт её из NSS-хранилища Mozilla, https://curl.se/docs/caextract.html).
Заголовок файла фиксирует дату снимка: «Certificate data from Mozilla
as of: Thu Nov 5 04:12:01 2026 GMT», 118 корневых сертификатов.
Исходные данные распространяются Mozilla по MPL-2.0; текст MPL-2.0
приложен к сборке — `licenses\MPL-2.0.txt`. Обновление файла —
просто скачать свежую выжимку с той же страницы и заменить.

Прежний файл из ранних сборок был старым безымянным снимком (148 корней,
из них 40 к 2026 году уже сняты Mozilla из хранилища) — заменён 24.11.2026.

### 1.10. Среда выполнения MinGW-w64 в лаунчере

`Proqu-Loader.exe` собран инструментами MinGW-w64 (в файле есть строки
`Mingw-w64 runtime failure:`, `runtime error %d`); среда времени
выполнения MinGW-w64 и, возможно, libgcc связаны с ним статически.
Текст лицензии среды выполнения MinGW-w64 взят из исходников проекта
(https://www.mingw-w64.org, файлы COPYING / DISCLAIMER в каталоге
mingw-w64-headers) и приложен к сборке: `licenses\MinGW-w64-COPYING.txt`
и `licenses\MinGW-w64-DISCLAIMER.txt`. На случай если лаунчер
компилировался с libgcc/libstdc++ (это GPLv3 с GCC Runtime Library
Exception) приложен и текст исключения —
`licenses\GCC-Runtime-Library-Exception-3.1.txt`.

### 1.11. yt-dlp

Стандартный standalone-бинарник `yt-dlp.exe`
(https://github.com/yt-dlp/yt-dlp) лежит в `bin\` сборки и
запускается как отдельный процесс; обновляется программой из GitHub
Releases проекта (версия 2026.11.23, определена по
строкам в бинарнике). Лицензия — GPL-3.0-or-later (PyInstaller-бандл);
исходный код — The Unlicense, посвящение в общественное
достояние: копирование, изменение и распространение (в том числе в
составе Proqu Loader) разрешены без всяких условий.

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

`runtime\libcrypto-3.dll` и `runtime\libssl-3.dll` — OpenSSL 3.0.16
(«OpenSSL 3.0.16 11 Feb 2025», версия взята из строк внутри DLL),
поставляются в составе бинарников Python 3.12.10 для Windows с
python.org и используются модулями `_ssl` и `_hashlib`. Начиная с
OpenSSL 3.x библиотека распространяется исключительно по Apache
License 2.0 (для 3.0 NOTICE-файла нет). Текст Apache-2.0 приложен к
сборке — `licenses\Apache-2.0.txt`; исходники —
https://www.openssl.org/source/ (версия 3.0.16).

### 1.13. libffi

`runtime\libffi-8.dll` — libffi 3.4.4 (в DLL: «LibFFI for Python
(libffi-3.4.4)»), сборка, поставляемая python.org вместе с бинарниками
Python для Windows; используется модулем `_ctypes`. Лицензия MIT:
текст — `licenses/libffi-MIT.txt`; исходники —
https://github.com/libffi/libffi.

### 1.14. SQLite

`runtime\sqlite3.dll` — SQLite 3.49.1 (в DLL: «3.49.1.0», сборка
«Release_v3.12.10_20250408.0» — собрана вместе с Python 3.12.10);
используется модулем `_sqlite3`. SQLite — общественное достояние:
«Anyone is free to copy, modify, publish, use, compile, sell, or
distribute the original SQLite code, either in source code form or as
a compiled binary, for any purpose, commercial or non-commercial, and
by any means» (https://www.sqlite.org/copyright.html). Отдельный текст
лицензии при распространении не требуется; справка —
`licenses/SQLite-public-domain.txt`.

### 1.15. Mesa (программный OpenGL в PySide6)

`runtime\Lib\site-packages\PySide6\opengl32sw.dll` — сборка Mesa
(llvmpipe), программный OpenGL-растеризатор, который Qt кладёт в
Windows-пакеты как запасной вариант на случай отсутствия аппаратного
OpenGL. Атрибуция Qt: «The llvmpipe software renderer allows running
of OpenGL applications without any hardware / driver support. Shipped
as part of the binary packages for Windows»
(https://doc.qt.io/qt-6/qt-attribution-llvmpipe.html); «opengl32sw.dll
is a build of Mesa llvmpipe and has never been the part of Qt itself»
(форум Qt). Ядро Mesa лицензируется по MIT: текст —
`licenses/Mesa-MIT.txt`; сведения о лицензиях компонентов —
https://docs.mesa3d.org/license.html.

## 2. Компоненты, скачиваемые программой из сети (в сборку не входят)

| Компонент | Версия, зафиксированная в коде | Лицензия | Источник |
| --- | --- | --- | --- |
| sing-box | 1.14.4 (`CORE_VERSION` в `vpn/core.py`) | GPL-3.0-or-later + запрет производным работам использовать имя проекта без согласия автора (см. п. 2.1) | https://github.com/SagerNet/sing-box |
| OpenFlux | 0.17.1 (`OFX_VERSION` в `vpn/core.py`) | GPL-3.0-or-later (в репозитории: «GNU General Public License v3.0 or later», файлы LICENSE и NOTICE) | https://github.com/p1neappleXpress/OpenFlux |

Эти программы запускаются Proqu Loader как отдельные процессы по адресу
`127.0.0.1:<порт>`; их код с кодом Proqu Loader не связан. Пользователь
получает их напрямую с GitHub по команде из интерфейса, поэтому
Proqu Loader их не распространяет и обязательств распространителя не
несёт; лицензии находятся в репозиториях проектов. Дополнительный пункт
лицензии sing-box об имени действует только для производных работ от
самого sing-box; Proqu Loader ядро не изменяет и не распространяет,
поэтому этот пункт на него не распространяется.

### 2.1. sing-box

Текст файла LICENSE репозитория (предоставлен владельцем сборки):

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

Формулировка «either version 3 of the License, or (at your option) any
later version» означает GPL-3.0-or-later. Последний абзац —
дополнительное условие сверх GPL: производные работы sing-box не вправе
использовать имя «sing-box» или указывать на связь с ним без
предварительного согласия автора.

## 3. Тексты лицензий в поставке

В сборке уже есть: `LICENSE.txt` Python (`runtime\LICENSE.txt`),
LICENSE qframelesswindow (`src\qframelesswindow\LICENSE`), BSD-2 текст
imageio-ffmpeg (`imageio_ffmpeg-0.8.1.dist-info\licenses\LICENSE`),
лицензии pip и встроенных в него пакетов
(`pip-26.3.dist-info\licenses\`), лицензии pywin32
(`pywin32-312.dist-info\licenses\`). Остальные тексты, требуемые
лицензиями, прилагаются к архиву в папке `licenses\` в его корне:

1. Тексты GNU LGPL v3, GNU GPL v3 и GNU GPL v2 — для PySide6, shiboken6
   и qframelesswindow (в метаданных колёс — только
   `LicenseRef-Qt-Commercial.txt`, https://www.gnu.org/licenses/). Текст
   GPLv2 приложен, потому что выражение лицензии PySide6 включает
   GPL-2.0-only.
2. Текст GPLv3 и указание на исходники для бинарника ffmpeg
   (https://www.gyan.dev/ffmpeg/builds/, раздел «source code @ github»).
3. Текст Apache-2.0 — для OpenSSL (`runtime\libcrypto-3.dll`,
   `runtime\libssl-3.dll`).
4. Тексты MIT — для libffi (`runtime\libffi-8.dll`) и Mesa
   (`PySide6\opengl32sw.dll`).
5. Текст лицензии среды выполнения MinGW-w64 (и GCC Runtime Library
   Exception, если используется libgcc) — для лаунчера.
6. Текст MPL-2.0 — для `ca-bundle.crt` (выжимка корневых сертификатов
   Mozilla, https://curl.se/ca/cacert.pem).
7. Текст GNU LGPL v2.1 — для библиотек FFmpeg под LGPL-2.1-or-later
   (cairo, FriBidi, libgme, libssh, GnuTLS).
8. Текст GNU LGPL v2.0 — для библиотек FFmpeg LAME 3.100
   (LGPL-2.0-only) и OpenAL Soft 1.25.2 (LGPL-2.0-or-later).
9. Необязательно: справка об общественном достоянии SQLite (текст
   лицензии не требуется).

Не требуют текста: SQLite (общественное достояние, п. 1.14) и
MSVC-библиотеки `vcruntime140*.dll`/`msvcp140*.dll` (условия Microsoft
для дистрибутивов приложений, п. 1.8).

Тексты лицензий стороннего кода, влинкованного в DLL и плагины Qt
(zlib, PCRE2, FreeType, HarfBuzz, libpng, libjpeg-turbo, libtiff,
libwebp и др.), собраны в `licenses\Qt-LICENSES\`; индекс —
`licenses\Qt-THIRD-PARTY-NOTICES.md`.

Все тексты собраны в папке [`licenses/`](licenses/): в релизном архиве
она лежит в корне, рядом с этим файлом; в публичном репозитории проекта
лежит та же папка.
Соответствие пунктов и файлов:

1 → `licenses/LGPL-3.0.txt`, `licenses/GPLv3.txt`, `licenses/GPLv2.txt`;
2 → `licenses/GPLv3.txt` + `licenses/ffmpeg-sources.txt` +
    `licenses/ffmpeg-libs-notices.txt` (указания на исходники сборки
    ffmpeg 9.0.2 gyan.dev и перечень встроенных библиотек);
3 → `licenses/Apache-2.0.txt`;
4 → `licenses/libffi-MIT.txt`, `licenses/Mesa-MIT.txt`;
5 → `licenses/MinGW-w64-COPYING.txt`, `licenses/MinGW-w64-DISCLAIMER.txt`,
    `licenses/GCC-Runtime-Library-Exception-3.1.txt`;
6 → `licenses/MPL-2.0.txt`;
7 → `licenses/LGPL-2.1.txt` (+ необязательная копия
    `licenses/pywin32-adodbapi-LGPL-2.1.txt`);
8 → `licenses/LGPL-2.0.txt`;
9 → `licenses/SQLite-public-domain.txt`.

`licenses/Python-3.12-LICENSE.txt` — копия уже находящегося в сборке
`runtime\LICENSE.txt` (дубль для полноты папки).

Тексты лицензий взяты из первоисточников: python.org, репозитории
FFmpeg и qt/qtbase (включая LICENSES модулей qtbase, qtimageformats и
qtsvg), mingw-w64, apache.org, libffi, Mesa (docs/license.rst +
атрибуция Qt для llvmpipe), sqlite.org, SPDX; текст GPL-3.0 сверен по
двум независимым зеркалам и совпадает байт-в-байт; версии
OpenSSL/libffi/SQLite/Mesa проверены по строкам в самих DLL сборки
(28.11.2026). Тексты LGPL-2.1 и LGPL-2.0 сверены с каноническими текстами
GNU; LGPL-2.1 обязателен для библиотек FFmpeg,
LGPL-2.0 — для LAME и OpenAL.

Ссылки на папку `licenses\` проставлены в README и в этом файле.

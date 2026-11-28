# Qt-THIRD-PARTY-NOTICES: сторонний код в бинарных файлах Qt

Этот файл — индекс сторонних компонентов, влинкованных в бинарные файлы
Qt 6.9.1, входящие в сборку Proqu Loader, и указатель на тексты их
лицензий. Область покрытия:

- 7 библиотек `Qt6*.dll`: Core, Gui, Network, PrintSupport, Svg,
  Widgets, Xml (теги v6.9.1 модулей qtbase, qtimageformats, qtsvg);
- 17 плагинов (qtbase, qtimageformats, qtsvg): imageformats qgif, qico,
  qjpeg, qicns, qtga, qtiff, qwbmp, qwebp, qsvg; platforms qwindows;
  tls qcertonlybackend, qopensslbackend, qschannelbackend;
  networkinformation qnetworklistmanager; generic qtuiotouchplugin;
  styles qmodernwindowsstyle; iconengines qsvgicon;
- переводы `translations\qt_*.qm` (qttranslations).

Тексты лицензий — в папке `Qt-LICENSES\` рядом с этим файлом.
Собственная лицензия Qt (LGPLv3) — `LGPL-3.0.txt`; письменное
предложение исходного кода (пп. 4(d)-(e) LGPLv3) —
`Qt-6.9.1-sources.txt`. opengl32sw.dll — не Qt: это Mesa llvmpipe
(MIT, `Mesa-MIT.txt`, п. 1.15 THIRD_PARTY_NOTICES.md). Распространение
бинарников Qt по LGPLv3 требует, помимо текста LGPLv3, воспроизведения
уведомлений об авторских правах и условиях лицензий стороннего кода,
статически влинкованного в эти бинарники, — что и обеспечивают этот
индекс и папка `Qt-LICENSES\`.

## 1. Методика и первоисточники

Список составлен по официальным метаданным Qt из исходников именно
той версии, что стоит в сборке (файлы `qt_attribution.json` в тегах
**v6.9.1** модулей qtbase, qtimageformats, qtsvg), и сверен с самими
бинарниками колеса `PySide6_Essentials-6.9.1-cp39-abi3-win_amd64.whl`
(SHA-256 `ad1ac94011492dba33051bc33db1c76a7d6f815a81c01422cb6220273b369145`,
совпадает с указанным в `Qt-6.9.1-sources.txt`): в Qt6Core.dll найдены
строки `1.3.1 (Qt)` (zlib) и `10.45 2025-02-05` (PCRE2); в Qt6Gui.dll —
`1.6.48` (libpng), типы FreeType/HarfBuzz/QD3D12*/QRhiVulkan; в
qjpeg.dll — `libjpeg-turbo version 3.0.3`; в qtiff.dll — пути сборки
libtiff; в Qt6Network.dll — данные Public Suffix List; в qwindows.dll —
QWinTabPointingDevice.

Версии компонентов ниже взяты из тегов v6.9.1 и бинарников. Внимание:
агрегированная страница документации Qt
https://doc.qt.io/qt-6.9/licenses-used-in-qt.html (документация ветки 6.9) показывает
более поздние версии (например, FreeType 2.14.1, HarfBuzz 11.5.0,
PCRE2 10.46, libpng 1.6.50) — это HEAD ветки 6.9.x, а не 6.9.1;
расхождение учтено. Отдельное расхождение: метаданные Qt для
libjpeg-turbo заявляют 3.1.0, но в теге v6.9.1
(`src/3rdparty/libjpeg/src/jconfig.h`: `LIBJPEG_TURBO_VERSION 3.0.3`) и
в самом бинарнике qjpeg.dll — **3.0.3**; здесь указана версия
бинарника.

Компоненты Qt, которых в этой сборке нет (не входят в 7 DLL и
17 плагинов): forkfd (Unix), Pixman (код NEON — только ARM),
DejaVu Fonts (плагин wasm), SQLite/драйверы SQL, D-Bus, xcb и
плагины X11/XCB, Cocoa (macOS), Android Native Style, ANGLE (в Qt 6.9
отсутствует), iAccessible2 (IDL-заголовки, без атрибуции), плагины
qpdf/qdirect2d/qminimal/qoffscreen/designer/sqldrivers/qmltooling/
platforminputcontexts и файлы Qt WebEngine (WebEngine из сборки удалён —
см. THIRD_PARTY_NOTICES.md, п. 1.2). Полный перечень поставляемых
файлов Qt — `Qt-6.9.1-sources.txt`.

Тексты в `Qt-LICENSES\` взяты байт-в-байт из каталога `LICENSES\`
тега v6.9.1 qtbase (для xsvg — qtsvg, для libtiff — qtimageformats);
файлы с пометкой «вендорский» — те, что Qt кладёт рядом с кодом
компонента в `src\3rdparty\`.

## 2. Сводная таблица

| Компонент | Версия | Лицензия (SPDX) | Текст(ы) в Qt-LICENSES\ | Где |
| --- | --- | --- | --- | --- |
| zlib | 1.3.1 | Zlib | Zlib.txt | Qt6Core.dll |
| PCRE2 | 10.45 | BSD-3-Clause + исключение для бинарных пакетов | LicenseRef-BSD-3-Clause-with-PCRE2-Binary-Like-Packages-Exception.txt, pcre2-LICENCE.md | Qt6Core.dll |
| PCRE2 SLJIT | 10.45 | BSD-2-Clause | BSD-2-Clause.txt, pcre2-LICENCE-SLJIT.txt | Qt6Core.dll |
| Double-conversion | 3.3.0 | BSD-3-Clause | BSD-3-Clause.txt | Qt6Core.dll |
| BLAKE2 (reference) | ed1974ea | CC0-1.0 OR Apache-2.0 | CC0-1.0.txt, Apache-2.0.txt | Qt6Core.dll |
| MD4 | — | общественное достояние (CC0-1.0) | CC0-1.0.txt | Qt6Core.dll |
| MD5 | — | общественное достояние (CC0-1.0) | CC0-1.0.txt | Qt6Core.dll |
| SHA-1 | — | общественное достояние | LicenseRef-SHA1-Public-Domain.txt | Qt6Core.dll |
| SHA-3 (Keccak) | 3.2 | CC0-1.0 | CC0-1.0.txt | Qt6Core.dll |
| SHA-3 brg_endian | 4b9e13ea | BSD-2-Clause | BSD-2-Clause.txt, sha3-BRG_ENDIAN_LICENSE.txt | Qt6Core.dll |
| SHA-384/512 (RFC 6234) | — | BSD-3-Clause | BSD-3-Clause.txt | Qt6Core.dll |
| SipHash | — | CC0-1.0 | CC0-1.0.txt | Qt6Core.dll |
| TinyCBOR | 0.6.1 | MIT | MIT.txt | Qt6Core.dll |
| Unicode UCD | 34 | Unicode-3.0 | Unicode-3.0.txt | Qt6Core.dll |
| Unicode CLDR | v46.1 | Unicode-3.0 | Unicode-3.0.txt | Qt6Core.dll |
| Apache Tika MIME-данные | 5101bc7f | Apache-2.0 | Apache-2.0.txt | Qt6Core.dll |
| Easing Equations (Penner) | — | BSD-3-Clause | BSD-3-Clause.txt | Qt6Core.dll |
| FreeType 2 | 2.13.3 | FTL OR GPL-2.0-only (используется по FTL) | FTL.txt, freetype-LICENSE.txt | Qt6Gui.dll |
| FreeType 2 — драйвер BDF | — | MIT | MIT.txt | Qt6Gui.dll |
| FreeType 2 — драйвер PCF | — | MIT AND MIT-open-group | MIT.txt, MIT-open-group.txt | Qt6Gui.dll |
| FreeType 2 — zlib | — | Zlib | Zlib.txt | Qt6Gui.dll |
| HarfBuzz-NG | 11.2.1 | MIT | MIT.txt | Qt6Gui.dll |
| libpng | 1.6.48 | Libpng AND libpng-2.0 | Libpng.txt, libpng-2.0.txt | Qt6Gui.dll |
| MD4C | 0.5.2 | MIT | MIT.txt | Qt6Gui.dll |
| Emoji Segmenter | 0.4.0 | Apache-2.0 | Apache-2.0.txt | Qt6Gui.dll |
| Adobe Glyph List (AGLFN) | 1.7 | BSD-3-Clause | BSD-3-Clause.txt | Qt6Gui.dll |
| sRGB-профиль ICC | — | ICC License | LicenseRef-ICC-License.txt | Qt6Gui.dll |
| WebGradients | — | MIT | MIT.txt | Qt6Gui.dll |
| Gray raster (из FreeType 2) | — | FTL OR GPL-2.0-only | FTL.txt | Qt6Gui.dll |
| Smooth Scaling Algorithm | — | BSD-2-Clause AND Imlib2 | BSD-2-Clause.txt, Imlib2.txt | Qt6Gui.dll |
| X Server helper (QRegion) | — | X11 AND HPND | X11.txt, HPND.txt | Qt6Gui.dll |
| D3D12 Memory Allocator | f128d39b | MIT | MIT.txt | Qt6Gui.dll |
| Mipmap generator for D3D12 | 0aa79ba | MIT | MIT.txt | Qt6Gui.dll |
| Vulkan Memory Allocator | 3.1.0 | MIT | MIT.txt | Qt6Gui.dll |
| Vulkan API Registry (vk.xml) | 1.3.223 | Apache-2.0 OR MIT | Apache-2.0.txt, MIT.txt | Qt6Gui.dll |
| OpenGL Headers | rev 27684 | MIT | MIT.txt | Qt6Gui.dll (заголовки) |
| OpenGL ES 2 Headers | rev 27673 | MIT | MIT.txt | Qt6Gui.dll (заголовки) |
| Public Suffix List (данные) | снимок 2025-01-22 | MPL-2.0 | MPL-2.0.txt | Qt6Network.dll |
| libpsl | 664f3dc | BSD-3-Clause | BSD-3-Clause.txt | Qt6Network.dll |
| XSVG | — | HPND-sell-variant | HPND-sell-variant.txt | Qt6Svg.dll, qsvg.dll, qsvgicon.dll |
| libjpeg-turbo | 3.0.3 | IJG AND BSD-3-Clause | IJG.txt, BSD-3-Clause.txt | qjpeg.dll |
| libtiff | 4.7.0 | libtiff | libtiff.txt | qtiff.dll |
| libwebp | 1.5.0 | BSD-3-Clause | BSD-3-Clause.txt, libwebp-COPYING.txt | qwebp.dll |
| Wintab API | — | LCS-Telegraphics | LicenseRef-Lcs-Telegraphics.txt | qwindows.dll, qtuiotouchplugin.dll |

Плагины qgif, qico, qicns, qtga, qwbmp, qsvg (каркас), qsvgicon
(движок), qwindows (платформа), qcertonlybackend, qopensslbackend,
qschannelbackend (TLS), qnetworklistmanager, qmodernwindowsstyle — код
Qt; стороннего кода не содержат. Переводы qt_*.qm — данные qttranslations
без стороннего кода. MSVC-библиотеки (msvcp140*.dll, vcruntime140*.dll в
`PySide6\` и `runtime\`) — п. 1.8 THIRD_PARTY_NOTICES.md.

## 3. Компоненты (уведомления об авторских правах)

Ниже для каждого компонента: уведомление об авторских правах
(воспроизводится при распространении бинарников), код лицензии и где
код компонента лежит в исходниках Qt (тег v6.9.1).

### 3.1. Qt6Core.dll (QtCore)

**zlib — Data Compression Library, версия 1.3.1.**
Copyright (C) 1995-2024 Jean-loup Gailly and Mark Adler.
Лицензия zlib — `Zlib.txt`. Используется в QtCore (сжатие данных,
qrc-ресурсы, ZIP). Upstream: https://zlib.net/. Код в Qt:
`qtbase/src/3rdparty/zlib`. Сверено по строке «1.3.1 (Qt)» в Qt6Core.dll.

**PCRE2, версия 10.45.**
Copyright (c) 1997-2024 University of Cambridge; Copyright (c) 2010-2024
Zoltan Herczeg.
Лицензия BSD-3-Clause с исключением для бинарных библиотеко-подобных
пакетов — `LicenseRef-BSD-3-Clause-with-PCRE2-Binary-Like-Packages-Exception.txt`;
оригинальный текст вендора (PCRE2 LICENCE) — `pcre2-LICENCE.md`.
Используется в QtCore (QRegularExpression). Upstream: http://www.pcre.org/.
Код: `qtbase/src/3rdparty/pcre2`. Сверено по строке «10.45 2025-02-05».

**PCRE2 — Stack-less Just-In-Time Compiler (SLJIT), версия 10.45.**
Copyright (c) 2009-2024 Zoltan Herczeg.
Лицензия BSD-2-Clause — `BSD-2-Clause.txt`; текст вендора —
`pcre2-LICENCE-SLJIT.txt`. SLJIT — JIT-часть PCRE2 (QRegularExpression).
Код: `qtbase/src/3rdparty/pcre2` (LICENCE-SLJIT). В сборке Windows x64
JIT включён (в qtbase отключается только для QNX/UIKit и ARM-срезов).

**Efficient Binary-Decimal and Decimal-Binary Conversion Routines
for IEEE Doubles (double-conversion), версия 3.3.0.**
Copyright 2006-2012, the V8 project authors.
Лицензия BSD-3-Clause — `BSD-3-Clause.txt`. Используется в QtCore
(преобразования double/locale). Upstream:
https://github.com/google/double-conversion. Код:
`qtbase/src/3rdparty/double-conversion`.

**BLAKE2 (reference implementation), версия ed1974ea83433eba7b2d95c5dcd9ac33cb847913.**
Copyright 2012, Samuel Neves <sneves@dei.uc.pt>.
Двойная лицензия CC0-1.0 OR Apache-2.0 — `CC0-1.0.txt`,
`Apache-2.0.txt`. Используется в QtCore (QCryptographicHash, Blake2b/2s).
Upstream: https://blake2.net/. Код: `qtbase/src/3rdparty/blake2`.

**MD4.**
Written by Alexander Peslyak (Solar Designer) <solar@openwall.com> in
2001, and placed in the public domain. There's absolutely no warranty.
Общественное достояние; справка — `CC0-1.0.txt`. Используется в
QtCore (QCryptographicHash). Код: `qtbase/src/3rdparty/md4`.

**MD5.**
Written by Colin Plumb in 1993, no copyright is claimed. Ian Jackson
<ian@chiark.greenend.org.uk>. Общественное достояние; справка —
`CC0-1.0.txt`. Используется в QtCore (QCryptographicHash). Код:
`qtbase/src/3rdparty/md5`.

**Secure Hash Algorithm SHA-1.**
Copyright (C) Dominik Reichl <dominik.reichl@t-online.de>; Copyright
(C) 2016 The Qt Company Ltd.
Общественное достояние (реализация Dominik Reichl) — текст:
`LicenseRef-SHA1-Public-Domain.txt`. Используется в QtCore
(QCryptographicHash). Код: `qtbase/src/3rdparty/sha1`.

**Secure Hash Algorithm SHA-3 — Keccak, версия 3.2.**
Guido Bertoni, Joan Daemen, Michaël Peeters and Gilles Van Assche. To
the extent possible under law, the implementers have waived all
copyright and related or neighboring rights to the source code in
this file.
Общественное достояние (CC0-1.0) — `CC0-1.0.txt`. Используется в
QtCore (QCryptographicHash, SHA3). Код: `qtbase/src/3rdparty/sha3`.

**Secure Hash Algorithm SHA-3 — brg_endian, версия 4b9e13ead2c5b5e41ca27c65de4dd69ae0bac228.**
Copyright (c) 1998-2013, Brian Gladman, Worcester, UK. All rights
reserved.
Лицензия BSD-2-Clause — `BSD-2-Clause.txt`; текст вендора —
`sha3-BRG_ENDIAN_LICENSE.txt`. Используется в QtCore (байтовый порядок
для Keccak). Код: `qtbase/src/3rdparty/sha3` (BRG_ENDIAN_LICENSE).

**Secure Hash Algorithms SHA-384 and SHA-512 (RFC 6234).**
Copyright (c) 2011 IETF Trust and the persons identified as authors
of the code.
Лицензия BSD-3-Clause — `BSD-3-Clause.txt`. Используется в QtCore
(QCryptographicHash, QMessageAuthenticationCode). Код:
`qtbase/src/3rdparty/rfc6234`.

**SipHash Algorithm.**
Copyright (C) 2012-2014 Jean-Philippe Aumasson; Copyright (C) 2012-2014
Daniel J. Bernstein <djb@cr.yp.to>; Copyright (C) 2016 Intel
Corporation.
Общественное достояние (CC0-1.0) — `CC0-1.0.txt`. Используется в
QtCore (QHash). Код: `qtbase/src/3rdparty/siphash`.

**TinyCBOR, версия 0.6.1.**
Copyright (C) 2015-2021 Intel Corporation.
Лицензия MIT — `MIT.txt`. Используется в QtCore
(QCborStreamReader/Writer). Upstream: https://github.com/intel/tinycbor.
Код: `qtbase/src/3rdparty/tinycbor`.

**Unicode Character Database (UCD), версия 34.**
Copyright (C) 1991-2022 Unicode, Inc.
Лицензия Unicode-3.0 — `Unicode-3.0.txt`. Данные UCD откомпилированы
в QtCore (qunicodetables). Upstream: https://www.unicode.org/ucd/. Код:
`qtbase/src/corelib/text` (таблицы, `qtbase/util/unicode`).

**Unicode Common Locale Data Repository (CLDR), версия v46.1.**
Copyright (C) 2004-2023 Unicode, Inc.
Лицензия Unicode-3.0 — `Unicode-3.0.txt`. Данные CLDR откомпилированы
в QtCore (QLocale, QTimeZone). Upstream: https://cldr.unicode.org/.
Код: `qtbase/src/corelib/text`, `qtbase/src/corelib/time`.

**Apache Tika MimeType Definitions, версия 5101bc7fb090ed7deffe56837d7633c9485a1e5d.**
Copyright 2024 The Apache Software Foundation.
Лицензия Apache-2.0 — `Apache-2.0.txt`. Копия данных Tika включена в
QtCore для QMimeDatabase на Windows (в Linux используется системный
shared-mime-info). Upstream:
https://github.com/apache/tika/tree/main/tika-core/src/main/resources/org/apache/tika/mime.
Код: `qtbase/src/corelib/mimetypes/3rdparty/tika-mimetypes.xml`.
Сверено по строкам QMimeXMLProvider/mime.cache в Qt6Core.dll.

**Easing Equations by Robert Penner.**
Copyright (c) 2001 Robert Penner.
Лицензия BSD-3-Clause — `BSD-3-Clause.txt`. Используются в QtCore
(QEasingCurve). Upstream: http://robertpenner.com/easing/. Код:
`qtbase/src/3rdparty/easing`.

### 3.2. Qt6Gui.dll (QtGui)

**Freetype 2, версия 2.13.3.**
Copyright (c) 2007-2014 Adobe Systems Incorporated; Copyright (c)
2000-2024 David Turner, Robert Wilhelm, Werner Lemberg и другие
авторы FreeType.
Двойная лицензия FTL OR GPL-2.0-only — используется по FreeType
License (FTL): `FTL.txt`; заявление FreeType о двойной лицензии —
`freetype-LICENSE.txt` (вендорский файл из исходников Qt). Используется
в QtGui и платформенном плагине (растеризация шрифтов). Upstream:
http://www.freetype.org. Код: `qtbase/src/3rdparty/freetype`. Сверено
по типам FT_FaceRec_/QFreeTypeFontDatabase в Qt6Gui.dll.

**Freetype 2 — поддержка Bitmap Distribution Format (BDF).**
Copyright (c) 2000 Computing Research Labs, New Mexico State
University; Copyright (c) 2001-2014 Francesco Zappa Nardelli.
Лицензия MIT — `MIT.txt` (драйвер BDF в сборке freetype).

**Freetype 2 — поддержка Portable Compiled Format (PCF).**
Copyright (c) 2001, 2012 David Turner, Robert Wilhelm, and Werner
Lemberg; Copyright (c) 2000-2014 Francesco Zappa Nardelli; Copyright
(c) 1990, 1994, 1998 The Open Group.
Лицензия MIT и MIT-open-group — `MIT.txt`, `MIT-open-group.txt`
(драйвер PCF в сборке freetype).

**Freetype 2 — zlib.**
Copyright (C) 1995-2023 Jean-loup Gailly and Mark Adler.
Лицензия zlib — `Zlib.txt` (gzip-потоки в freetype).

**HarfBuzz-NG, версия 11.2.1.**
Copyright © 2010-2022 Google, Inc. и другие авторы HarfBuzz.
Лицензия MIT — `MIT.txt`. Используется в QtGui (формирование текста,
QFontEngine). Upstream: http://harfbuzz.org. Код:
`qtbase/src/3rdparty/harfbuzz-ng`. Сверено по символам
harfbuzzFace/harfbuzzFont в Qt6Gui.dll.

**LibPNG, версия 1.6.48.**
Copyright (c) 1995-2025 The PNG Reference Library Authors; Copyright
(c) 2000-2025 Cosmin Truta; Copyright (c) 1998-2018 Glenn
Randers-Pehrson; Copyright (c) 1996-1997 Andreas Dilger; Copyright
(c) 1995-1996 Guy Eric Schalnat, Group 42, Inc.
Лицензии libpng и PNG Reference Library version 2 — `Libpng.txt` и
`libpng-2.0.txt`. Используется в QtGui (декодирование PNG в
QImageReader). Upstream: http://www.libpng.org/pub/png/libpng.html.
Код: `qtbase/src/3rdparty/libpng`. Сверено по строке «1.6.48» в
Qt6Gui.dll.

**MD4C, версия 0.5.2.**
Copyright © 2016-2024 Martin Mitáš.
Лицензия MIT — `MIT.txt`. Используется в QtGui (Markdown в
QTextDocument). Upstream: https://github.com/mity/md4c. Код:
`qtbase/src/3rdparty/md4c`.

**Emoji Segmenter, версия 0.4.0.**
Copyright 2019 Google LLC.
Лицензия Apache-2.0 — `Apache-2.0.txt`. Используется в QtGui
(разбор последовательностей эмодзи). Upstream:
https://github.com/google/emoji-segmenter. Код:
`qtbase/src/3rdparty/emoji-segmenter`.

**Adobe Glyph List For New Fonts (aglfn), версия 1.7.**
Copyright 2002, 2003, 2005, 2006, 2008, 2010, 2015 Adobe Systems.
Лицензия BSD-3-Clause — `BSD-3-Clause.txt`. Используется в QtGui
(генерация PDF: имена глифов). Upstream:
https://github.com/adobe-type-tools/agl-aglfn. Код:
`qtbase/src/gui/text/qfontsubset_agl.cpp`.

**sRGB color profile (файл sRGB2014.icc).**
Copyright International Color Consortium, 2015.
Лицензия ICC — `LicenseRef-ICC-License.txt`. Профиль внедряется в
PDF/A-1b, создаваемый QPdfWriter (QtGui/QPrintSupport). Код:
`qtbase/src/3rdparty/icc/sRGB2014.icc`.

**WebGradients.**
Copyright (c) 2017 itmeo.
Лицензия MIT — `MIT.txt`. Пресеты QGradient в QtGui. Upstream:
https://webgradients.com/. Код (сгенерированные данные):
`qtbase/src/gui/painting/qbrush.cpp` (источник —
`qtbase/util/gradientgen/webgradients.css`).

**Anti-aliasing rasterizer from FreeType 2 (gray raster).**
Copyright 2000-2016 by David Turner, Robert Wilhelm, and Werner
Lemberg.
Двойная лицензия FTL OR GPL-2.0-only — используется по FTL: `FTL.txt`.
Растеризатор qgrayraster в QtGui (paint engine). Код:
`qtbase/src/gui/painting/qgrayraster.c`.

**Smooth Scaling Algorithm.**
Copyright (C) 2004, 2005 Daniel M. Duley; (C) Carsten Haitzler and
various contributors; (C) Willem Monsuwe <willem@stack.nl>.
Лицензии BSD-2-Clause и Imlib2 — `BSD-2-Clause.txt`, `Imlib2.txt`.
Используется в QtGui (QImage::transformed()). Код:
`qtbase/src/gui/painting/qimagescale.cpp`.

**X Server helper.**
Copyright (c) 1987, 1988 X Consortium; Copyright 1987, 1988 by
Digital Equipment Corporation, Maynard, Massachusetts.
Лицензии X11 и HPND — `X11.txt`, `HPND.txt`. Используется в QtGui
(алгоритмы отсечения QRegion). Upstream: https://www.x.org/. Код:
`qtbase/src/gui/painting/qregion.cpp`.

**D3D12 Memory Allocator, версия f128d39b7a95b4235bd228d231646278dc6c24b2.**
Copyright (c) 2019-2022 Advanced Micro Devices, Inc. All rights
reserved.
Лицензия MIT — `MIT.txt`. Управление памятью в D3D12-бэкенде QRhi
(Qt6Gui.dll). Upstream:
https://github.com/GPUOpen-LibrariesAndSDKs/D3D12MemoryAllocator. Код:
`qtbase/src/3rdparty/D3D12MemoryAllocator`. Сверено по типам QD3D12* в
Qt6Gui.dll.

**Mipmap generator for D3D12, версия 0aa79bad78992da0b6a8279ddb9002c1753cb849.**
Copyright (c) 2015 Microsoft.
Лицензия MIT — `MIT.txt`. Вычислительный шейдер генерации MIP-уровней
в D3D12-бэкенде QRhi. Upstream:
https://github.com/microsoft/DirectX-Graphics-Samples. Код:
`qtbase/src/gui/rhi/mipmap.hlsl`.

**Vulkan Memory Allocator, версия 3.1.0.**
Copyright (c) 2017-2024 Advanced Micro Devices, Inc. All rights
reserved.
Лицензия MIT — `MIT.txt`. Управление памятью в Vulkan-бэкенде QRhi
(Qt6Gui.dll; QRhiVulkan в сборке присутствует). Upstream:
https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator. Код:
`qtbase/src/3rdparty/VulkanMemoryAllocator`.

**Vulkan API Registry (vk.xml), версия 1.3.223.**
Copyright (c) 2015-2022 The Khronos Group Inc.
Лицензия Apache-2.0 OR MIT — `Apache-2.0.txt`, `MIT.txt`. Реестр
API, по которому сгенерированы классы QVulkanFunctions/
QVulkanDeviceFunctions (QtGui). Upstream: https://www.khronos.org/.
Код: `qtbase/src/gui/vulkan/vk.xml`.

**OpenGL Headers, ревизия 27684.**
Copyright (c) 2013-2014 The Khronos Group Inc.
Лицензия MIT — `MIT.txt`. Заголовки qopenglext.h в QtGui. Upstream:
https://www.khronos.org/.

**OpenGL ES 2 Headers, ревизия 27673.**
Copyright (c) 2013-2014 The Khronos Group Inc.
Лицензия MIT — `MIT.txt`. Заголовки qopengles2ext.h в QtGui. Upstream:
https://www.khronos.org/.

### 3.3. Qt6Network.dll (QtNetwork)

**The Public Suffix List (данные), снимок 2025-01-22
(47264b57765919188b9f4144de8d95cf77e1b6dc).**
Список Public Suffix List — инициатива Mozilla, поддерживается
сообществом (https://github.com/publicsuffix/list).
Лицензия MPL-2.0 — `MPL-2.0.txt`. Данные вкомпилированы в Qt6Network.dll
(QNetworkCookieJar: защита от «суперкуки»). Upstream:
http://publicsuffix.org/. Сверено по строкам psl в Qt6Network.dll.

**libpsl — C library to handle the Public Suffix List, версия 664f3dc85259ec65e30248a61fa1c45b7b0e4c3f.**
Copyright 2014-2016 The Chromium Authors. All rights reserved.
Лицензия BSD-3-Clause — `BSD-3-Clause.txt`. Сжатие/поиск по вкомпилированному
списку суффиксов. Upstream: https://github.com/rockdaboot/libpsl. Код:
`qtbase/src/3rdparty/libpsl`.

### 3.4. qtsvg (Qt6Svg.dll, qsvg.dll, qsvgicon.dll)

**XSVG.**
Copyright 2002 USC/Information Sciences Institute.
Лицензия HPND-sell-variant — `HPND-sell-variant.txt`. Код обработчика
SVG в qtsvg (qsvghandler.cpp). Upstream: проект XSVG. Код:
`qtsvg/src/svg/qsvghandler.cpp`.

### 3.5. Плагины qtbase (qjpeg.dll), qtimageformats (qtiff.dll, qwebp.dll), платформа (qwindows.dll, qtuiotouchplugin.dll)

**LibJPEG-turbo, версия 3.0.3** *(в бинарнике qjpeg.dll; метаданные Qt
заявляют 3.1.0 — см. раздел 1)*.
Copyright (C) 2009-2024 D. R. Commander и другие авторы libjpeg-turbo;
Copyright (C) 1991-2020 Thomas G. Lane, Guido Vollbeding (IJG).
Лицензии IJG и BSD-3-Clause — `IJG.txt`, `BSD-3-Clause.txt`.
Используется плагином qjpeg (декодирование JPEG). Upstream:
http://libjpeg-turbo.virtualgl.org/. Код:
`qtbase/src/3rdparty/libjpeg`. Сверено по строке «libjpeg-turbo
version 3.0.3» в qjpeg.dll.

**TIFF Software Distribution (libtiff), версия 4.7.0.**
Copyright (c) 1988-1997 Sam Leffler; Copyright (c) 1991-1997 Silicon
Graphics, Inc.
Лицензия libtiff — `libtiff.txt` (канонический текст SPDX из LICENSES
qtimageformats; идентичен файлу COPYRIGHT в комплекте исходников).
Используется плагином qtiff. Upstream:
http://www.simplesystems.org/libtiff/. Код:
`qtimageformats/src/3rdparty/libtiff`. Сверено по строкам libtiff в
qtiff.dll.

**WebP (libwebp), версия 1.5.0.**
Copyright (c) 2010, Google Inc. All rights reserved.
Лицензия BSD-3-Clause — `BSD-3-Clause.txt`; текст вендора —
`libwebp-COPYING.txt`. Используется плагином qwebp. Upstream:
https://developers.google.com/speed/webp/. Код:
`qtimageformats/src/3rdparty/libwebp`.

**Wintab API.**
Copyright 1991-1998 by LCS/Telegraphics.
Лицензия LCS-Telegraphics — `LicenseRef-Lcs-Telegraphics.txt`
(свободное использование, копирование и распространение текста API).
Используется платформенным плагином qwindows и плагином qtuiotouch
(планшетные события). Код: `qtbase/src/3rdparty/wintab`. Сверено по
типу QWinTabPointingDevice в qwindows.dll.

## 4. Соответствие файлов в Qt-LICENSES\

- `Zlib.txt` — zlib, FreeType-zlib;
- `LicenseRef-BSD-3-Clause-with-PCRE2-Binary-Like-Packages-Exception.txt`
  (+ `pcre2-LICENCE.md`, вендорский) — PCRE2;
- `BSD-2-Clause.txt` (+ `pcre2-LICENCE-SLJIT.txt`,
  `sha3-BRG_ENDIAN_LICENSE.txt`, вендорские) — PCRE2-SLJIT, brg_endian,
  Smooth Scaling;
- `BSD-3-Clause.txt` — double-conversion, easing, SHA-384/512, aglfn,
  libpsl, libwebp, libjpeg-turbo (вместе с IJG);
- `CC0-1.0.txt` — BLAKE2 (вариант CC0), MD4, MD5, SHA-3 (Keccak),
  SipHash;
- `Apache-2.0.txt` — BLAKE2 (вариант), Apache Tika MIME-данные, Emoji
  Segmenter, Vulkan API Registry (вариант);
- `MIT.txt` — HarfBuzz, TinyCBOR, MD4C, WebGradients, D3D12 Memory
  Allocator, Mipmap generator, Vulkan Memory Allocator, Vulkan API
  Registry (вариант), заголовки OpenGL/OpenGL ES 2, драйверы BDF/PCF
  FreeType;
- `MIT-open-group.txt` — FreeType-PCF (вместе с MIT);
- `FTL.txt` (+ `freetype-LICENSE.txt`, вендорский) — FreeType, gray
  raster;
- `Libpng.txt`, `libpng-2.0.txt` — libpng;
- `IJG.txt` — libjpeg-turbo (вместе с BSD-3-Clause);
- `libtiff.txt` — libtiff;
- `libwebp-COPYING.txt` (вендорский) — libwebp (вместе с
  BSD-3-Clause);
- `LicenseRef-ICC-License.txt` — sRGB-профиль ICC;
- `LicenseRef-Lcs-Telegraphics.txt` — Wintab;
- `LicenseRef-SHA1-Public-Domain.txt` — SHA-1;
- `X11.txt`, `HPND.txt` — X Server helper;
- `Imlib2.txt` — Smooth Scaling (вместе с BSD-2-Clause);
- `Unicode-3.0.txt` — UCD, CLDR;
- `MPL-2.0.txt` — Public Suffix List (данные);
- `HPND-sell-variant.txt` — XSVG.

Файлы без пометки «вендорский» — байт-в-байт из `LICENSES\` тегов
v6.9.1 qtbase/qtsvg/qtimageformats; «вендорские» — файлы лицензий из
`src\3rdparty\` тех же тегов. Проверено 28.11.2026.

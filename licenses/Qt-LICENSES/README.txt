Тексты лицензий стороннего кода, влинкованного в бинарные файлы Qt 6.9.1
(7 библиотек Qt6*.dll: Core, Gui, Network, PrintSupport, Svg, Widgets,
Xml; 17 плагинов), поставляемые вместе со сборкой Proqu Loader.
Индекс компонентов и соответствие «компонент -> файлы» —
Qt-THIRD-PARTY-NOTICES.md в каталоге уровнем выше (licenses\).

Происхождение файлов (проверено 28.11.2026):

- файлы с именами SPDX (MIT.txt, BSD-3-Clause.txt, Zlib.txt, FTL.txt,
  CC0-1.0.txt, Apache-2.0.txt, MPL-2.0.txt, Unicode-3.0.txt, X11.txt,
  HPND.txt, HPND-sell-variant.txt, IJG.txt, Imlib2.txt, Libpng.txt,
  libpng-2.0.txt, libtiff.txt, MIT-open-group.txt,
  LicenseRef-ICC-License.txt, LicenseRef-Lcs-Telegraphics.txt,
  LicenseRef-SHA1-Public-Domain.txt,
  LicenseRef-BSD-3-Clause-with-PCRE2-Binary-Like-Packages-Exception.txt)
  скопированы байт-в-байт из каталога LICENSES исходников Qt в тегах
  v6.9.1:
    qtbase     https://code.qt.io/cgit/qt/qtbase.git/tree/LICENSES?h=v6.9.1
               (коммит тега 2ad23cd72d5f122f88ce95792a4323d639c27d25)
    qtsvg      https://code.qt.io/cgit/qt/qtsvg.git/tree/LICENSES?h=v6.9.1
               (HPND-sell-variant.txt — для XSVG в qsvghandler.cpp)
    qtimageformats
               https://code.qt.io/cgit/qt/qtimageformats.git/tree/LICENSES?h=v6.9.1
               (libtiff.txt — для плагина qtiff)
- файлы с пометкой «вендорский» (freetype-LICENSE.txt, pcre2-LICENCE.md,
  pcre2-LICENCE-SLJIT.txt, sha3-BRG_ENDIAN_LICENSE.txt,
  libwebp-COPYING.txt) — файлы лицензий, лежащие рядом с кодом
  компонентов в src\3rdparty\ тех же тегов v6.9.1.

Версии сторонних библиотек соответствуют тегу v6.9.1 и сверены с самими
бинарниками колёс PySide6 6.9.1 (см. раздел 1
Qt-THIRD-PARTY-NOTICES.md). Письменное предложение исходного кода Qt
(пп. 4(d)-(e) LGPLv3) — Qt-6.9.1-sources.txt в этом же каталоге
(licenses\); текст LGPLv3 — LGPL-3.0.txt.

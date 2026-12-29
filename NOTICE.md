# Third-party notices

This project is released under the MIT License (see `LICENSE`), except for the
components listed below, which keep their own licenses and attribution:

## Saira font

- Files:
  - `fonts/SairaEndfield-Regular.woff2`, `fonts/SairaEndfield-Medium.woff2`, `fonts/SairaEndfield-SemiBold.woff2`, `fonts/SairaEndfield-Bold.woff2`, `fonts/SairaEndfield-ExtraBold.woff2` (derived instances with merged fallback glyphs; WOFF2, subset to practical Unicode blocks since v1.2.0)
  - `pages/boot/fonts/boot-saira.woff2` (variable font subset to ASCII + U+2014, WOFF2)
- Source: Saira — Copyright 2020 The Saira Project Authors (https://github.com/Omnibus-Type/Saira)
- License: SIL Open Font License, Version 1.1 (full text in `fonts/Saira-OFL.txt`)
- Changes: static instances were generated at weights 400/500/600/700/800, wdth pinned at 100,
  and fallback glyphs (see below) were merged into each weight. The derivative family is named
  "Saira Endfield".

## Noto symbol fonts (merged fallback glyphs)

- Source fonts:
  - Noto Sans Symbols 2 — `NotoSansSymbols2-Regular.ttf`
  - Noto Sans Symbols — `NotoSansSymbols-Regular.ttf`
  - Noto Sans Math — `NotoSansMath-Regular.ttf`
- Source: https://github.com/notofonts/noto-fonts
- Copyright: The Noto Project Authors
- License: SIL Open Font License, Version 1.1 (full text in `fonts/Noto-OFL.txt`)
- Changes: subsets containing only codepoints missing from Saira were merged into the
  "Saira Endfield" weights (scaled to 1000 units per em where needed).

## DejaVu Sans font (merged fallback glyphs)

- Source font: DejaVu Sans (`DejaVuSans.ttf`), as distributed with matplotlib
- Source: https://dejavu-fonts.github.io/
- Copyright / license: Bitstream Vera Fonts Copyright and DejaVu changes (full text in
  `fonts/DejaVu-LICENSE.txt`)
- Changes: a subset containing only codepoints missing from Saira and the Noto fonts was
  scaled to 1000 units per em and merged into the "Saira Endfield" weights.

## endfield-ui skill components

- Files: `pages/boot/endfield.css`, `pages/boot/contours/contour-a.svg`, `pages/boot/contours/contour-b.svg`
- Source: https://github.com/hhikr/endfield-ui-skill (design rules, web kit, contour SVGs)
- The skill's author states that its code, templates, tokens and rules may be freely used.
- Only style structure and rules are borrowed; no game assets (fonts, logos, icons,
  artwork, screenshots or copy) are included. This project is not affiliated with
  Hypergryph / 鹰角网络 or its affiliates.

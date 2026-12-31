maplemono-otf fonts
===================

## Description

`maplemono-otf` is a font family with mono/code support (actual version v8.005).
Official site is https://github.com/subframe7536/maple-font.
Maple Mono typeface family are available under the SIL Open Font License 1.1 license.

## Contents

* the `tex/`   directory holds the fontspec configuration files and the .sty file;
* the `doc/`   directory holds short documentation with samples;
* the `font/`  directory holds the font files (16 OTF files `MapleMono-<Weight>[Italic].otf`: Thin, ExtraLight, Light, Regular, Medium, SemiBold, Bold, ExtraBold, with true italics; `MapleMono-Italic.otf` for the Regular italic) and the license `OFL.txt`. They come from the official release (`MapleMono-OTF.zip`, default preset with ligatures).

## Usage

lualatex/xelatex and fontspec are necessary in order to use Maple Mono fonts.

Ligatures (feature `calt`) are active by default, and can be disabled (`nolig`); the same font files serve both versions.

```latex
\usepackage{maplemono-otf}                      % default monofont = Regular, ligatures
\usepackage[nolig,weight=Light]{maplemono-otf}  % Light, no ligatures
\usepackage[nott]{maplemono-otf}                % only fontspec files and font families
```

Options: `weight=` (Thin, ExtraLight, Light, Regular, Medium, SemiBold, Bold, ExtraBold), `nolig` (alias `noligatures`), `zero` (slashed zero), `nott` (no default monofont), `scale=` (default `MatchLowercase`), `StylisticSet`, `CharacterVariant`, `RawFeature`.

Font families: `\maplemono`, `\maplemonothin`, `\maplemonoextralight`, `\maplemonolight`, `\maplemonomedium`, `\maplemonosemibold`, `\maplemonobold`, `\maplemonoextrabold`.

Features of the fonts: `ss01`-`ss13`, `cv01`-`cv13`, `cv31`-`cv47` (italic), `cv61`-`cv69`, `zero`, `frac`, `numr`, `dnom`, `sups`, `subs`, `sinf`, `ordn`, `case`.

## Installation

This package is meant to be installed automatically by TeXLive, MikTeX, etc.  
Otherwise, `maplemono-otf` can be installed under TEXMFHOME or TEXMFLOCAL, f.i.

+ sty file (`tex/*.sty`) in directory `texmf-local/tex/latex/maplemono-otf/`
+ fontspec files (`tex/*.fontspec`) in directory `texmf-local/tex/latex/maplemono-otf/`
+ documentation (from doc/ directory) in `texmf-local/doc/fonts/.../maplemono-otf/`
+ font files (from font/ directory) in `texmf-local/fonts/opentype/.../maplemono-otf/`

Don't forget to rebuild the file database (mktexlsr or so) if you install under TEXMFLOCAL.  
Finally, you may want to make the system font database aware of the Maple Mono fonts (fontconfig under Linux).

## License

* Files are distributed under the terms of the LaTeX Project
Public License from CTAN archives in directory macros/latex/base/lppl.txt.  
Either version 1.3 or, at your option, any later version.  
Maple Mono family typeface are available under the SIL Open Font License 1.1 license.

## Changes
* v8.005 (experimental).

---
Copyright 2026 C. Pierquet
E-mail: cpierquet (at) outlook (dot) fr

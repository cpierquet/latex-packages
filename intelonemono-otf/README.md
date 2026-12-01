intelonemono-otf fonts
======================

## Description

`intelonemono-otf` provides fontspec files (and font families) for the Intel One Mono typeface,
with or without programming ligatures, in three weights (Light, Regular, Medium).  
Official repo is https://github.com/intel/intel-one-mono  
Intel One Mono is available under the SIL Open Font License 1.1 license.

## Contents

* the `tex/`   directory holds the fontspec configuration files and the .sty file;
* the `doc/`   directory holds short documentation with samples;
* the `fonts/` directory holds the font files (Light, Regular, Medium, Bold + italics).

## Usage

lualatex/xelatex and fontspec are necessary in order to use Intel One Mono fonts.

Ligatures of Intel One Mono are not active by default: they are enabled by the stylistic set ss01.
So there are two versions, "Mono" (without ligatures) and "Code" (with ligatures, `StylisticSet=1`).

| Version                  | global                                           | locally                    | bold      |
|--------------------------|--------------------------------------------------|----------------------------|-----------|
| Regular                  | `\setmonofont{IntelOneMono}[options]`            | `\intelonemono`            | Bold      |
| Medium                   | `\setmonofont{IntelOneMono-Medium}[options]`     | `\intelonemonomedium`      | Bold      |
| Light                    | `\setmonofont{IntelOneMono-Light}[options]`      | `\intelonemonolight`       | Medium    |
| Regular + ligatures      | `\setmonofont{IntelOneMonoCode}[options]`        | `\intelonemonocode`        | Bold      |
| Medium + ligatures       | `\setmonofont{IntelOneMonoCode-Medium}[options]` | `\intelonemonocodemedium`  | Bold      |
| Light + ligatures        | `\setmonofont{IntelOneMonoCode-Light}[options]`  | `\intelonemonocodelight`   | Medium    |

Package option: `scale=` (default `MatchLowercase`) for the font families defined by the package.

Other stylistic sets of the font can be added through the fontspec options, f.i.
`\setmonofont{IntelOneMonoCode}[StylisticSet={1,2,3}]`:
ss02 arrow forms for `<=` and `>=` (with ss01), ss03 `www` ligature, ss04 round-top 3,
ss11 raised colon (figures only), ss12 raised colon (global).

## Installation

This package is meant to be installed automatically by TeXLive, MikTeX, etc.  
Otherwise, `intelonemono-otf` can be installed under TEXMFHOME or TEXMFLOCAL, f.i.

+ sty file (`tex/intelonemono-otf.sty`) in directory `texmf-local/tex/latex/intelonemono-otf/`
+ fontspec files (`tex/*.fontspec`) in directory `texmf-local/tex/latex/intelonemono-otf/`
+ documentation (from doc/ directory) in `texmf-local/doc/fonts/public/intelonemono-otf/`
+ font files in `texmf-local/fonts/opentype/public/intelonemono-otf/`

Don't forget to rebuild the file database (mktexlsr or so) if you install under TEXMFLOCAL.  
Finally, you may want to make the system font database aware of the `intelonemono-otf` fonts (fontconfig under Linux).

## License

* Files are distributed under the terms of the LaTeX Project
* Public License from CTAN archives in directory macros/latex/base/lppl.txt.
* Either version 1.3 or, at your option, any later version.
* Intel One Mono fonts: SIL Open Font License 1.1 (add the upstream `OFL.txt` next to the fonts).

## Changes
* v1.5.0 (experimental).

---
Copyright 2026 C. Pierquet  
E-mail: cpierquet (at) outlook (dot) fr

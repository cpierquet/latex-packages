openmono
========

## Description

`openmono` is a small (internal) LaTeX package to use the OpenMono typeface with `lualatex` or `xelatex`,
choosing the weight and the width by options (actual version v1.001).  
Official site is https://openmono.com (sources: https://github.com/anomalyco/openmono).  
OpenMono is built on Iosevka and is available under the SIL Open Font License 1.1 license.

The family comes in 9 weights (Thin to Black) and 5 widths (Normal, SemiCondensed, Condensed,
ExtraCondensed, UltraCondensed), upright and italic: 90 `TTF` files.
The package does not use `fontspec` configuration files: the file names
(`OpenMono-<Width><Weight><Italic>.ttf`) are built from the options.

## Contents

* `openmono.sty`      the package;
* `openmono-doc.tex`  documentation with samples (and its compiled version `openmono-doc.pdf`).

The fonts are **not** included (see Installation).

## Usage

lualatex/xelatex is necessary in order to use OpenMono fonts.

    \usepackage{openmono}                                    % Regular, Normal width
    \usepackage[weight=Light]{openmono}
    \usepackage[weight=Medium,width=SemiCondensed]{openmono}
    \usepackage[tt=false]{openmono}                          % do not change \ttfamily

Options (case-insensitive values):

| Option        | Meaning                                                                    |
|---------------|----------------------------------------------------------------------------|
| `weight=`     | `Thin`, `ExtraLight`, `Light`, `Regular` (default), `Medium`, `SemiBold`, `Bold`, `ExtraBold`, `Black` |
| `boldweight=` | weight of `\bfseries` (default `auto`: weight + 3 steps, capped at `Black`) |
| `width=`      | `Normal` (default), `SemiCondensed`, `Condensed`, `ExtraCondensed`, `UltraCondensed` |
| `wide`        | alias of `width=Normal`                                                    |
| `scale=`      | `fontspec` scale (default `MatchLowercase`)                                |
| `ligatures=`  | `true` (default) or `false` (the 55 code ligatures are in `calt`)          |
| `cv=`         | character variants, f.i. `cv={1,3}` (cv01 tall slashed zero, cv02 single-storey a, cv03 tailed f, cv04 double-storey g) |
| `rawfeature=` | raw OpenType features, f.i. `rawfeature={+zero}`                           |
| `tt=`         | `true` (default) or `false`: OpenMono as `\ttfamily` font                  |

The package defines `\openmono` (the font family with the package options) and `\NewOpenMonoFamily`
to define other families, the options of the package being the default values:

    \NewOpenMonoFamily\monocond{width=Condensed,weight=Medium}
    \NewOpenMonoFamily\mononolig{ligatures=false}
    {\monocond Some narrow code}

By default, `\bfseries` uses the weight three steps above the base weight, in the same width
(Thin -> Regular, ExtraLight -> Medium, Light -> SemiBold, Regular -> Bold, Medium -> ExtraBold,
SemiBold/Bold/ExtraBold/Black -> Black).

## Installation

Download the fonts from https://github.com/anomalyco/openmono/releases/latest
(`OpenMonoAll.zip`, use the `OpenMono-1.001/ttf` directory) and put the `TTF` files in a place where
`lualatex`/`xelatex` find them (a TEXMF tree, or the system fonts).  
The whole family is about 100 MB: you only need the files of the weights/widths you use
(one family = 4 files, about 1 MB each).

Put `openmono.sty` in your working directory or in a TEXMF tree, f.i. `texmf-local/tex/latex/openmono/`
(don't forget to rebuild the file database, `mktexlsr` or so, if you install under TEXMFLOCAL).

## License

* `openmono.sty` and its documentation are distributed under the terms of the LaTeX Project
Public License from CTAN archives in directory macros/latex/base/lppl.txt.
Either version 1.3 or, at your option, any later version.
* OpenMono fonts: SIL Open Font License 1.1 (https://openfontlicense.org/), see the `OFL.txt` of the fonts.

## Changes
* v1.001 (initial version).

---
Copyright 2026 C. Pierquet  
E-mail: cpierquet (at) outlook (dot) fr

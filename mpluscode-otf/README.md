# mpluscode-otf

Support of the **M PLUS Code Latin (LIG)** fonts (OpenType, 7 weights, 2 widths, version 1.000) for `LuaLaTeX` and `XeLaTeX`, in the spirit of `mplus1code-otf` and `cascadiamono-otf`.

- Fonts: <https://github.com/coz-m/MPLUS_FONTS> (files `MPLUSCodeLIGLatin50-*.otf` and `MPLUSCodeLIGLatin60-*.otf`), SIL Open Font License 1.1.
- Fonts are **bundled** in the folder `fonts/`: the 14 OTF files (7 weights: `Thin`, `ExtraLight`, `Light`, `Regular`, `Medium`, `SemiBold`, `Bold`, for the widths 50 and 60), under the SIL Open Font License 1.1 (see `fonts/Licence-MPLUS-OFL.txt`).

The version of the package follows the version of the fonts (1.000).

## What these fonts are

The fonts are the `M PLUS 1 Code` fonts without the Japanese part (no kana, no kanji): 718 characters, French fully covered, about 90 kB per file (instead of 1 to 1.2 MB). In width 50, the outlines are the same as those of `M PLUS 1 Code`; in width 60, the outlines are different (wider advance). For Japanese, use `mplus1code-otf`.

## Features

- `calt` ligatures, on by default, disabled with `Contextuals=AlternateOff` (package option `nolig`).
- `ss01` (`zero.std`), `cv01` (`zero.dot`, dotted zero), `cv02` (standard `M`, `W`, `w`; package option `stdmw`).
- No italic in the fonts: the italic is a synthetic slant (`AutoFakeSlant=0.2`, set in the fontspec files).

## Files

- `fonts/` : the 14 OTF files (`MPLUSCodeLIGLatin50-*.otf` and `MPLUSCodeLIGLatin60-*.otf`) and the license of the fonts (`Licence-MPLUS-OFL.txt`)
- `tex/mpluscode-otf.sty` : package (options `width`, `weight`, `nolig`, `stdmw`, `nott`, `scale`...)
- `tex/MPLUSCodeLIGLatin60.fontspec` (Regular, width 60), `-Thin`, `-ExtraLight`, `-Light`, `-Medium`, `-SemiBold`, `-Bold`; same for `MPLUSCodeLIGLatin50` (14 files)
- `doc/mpluscode-otf-doc.tex` and `doc/mpluscode-otf-doc.pdf` : documentation (compile with `lualatex`; needs the packages `piton`, `libertinus-otf` and the IBM Plex Mono fonts), with the two charts `doc/ligature-list-01.pdf` and `doc/ligature-list-02.pdf`

Bold is mapped as follows: Thin to Regular, ExtraLight to Medium, Light to SemiBold, others to Bold.

## Usage

```latex
\usepackage{mpluscode-otf}                      % default monofont = Regular, width 60, with ligatures
\usepackage[width=50]{mpluscode-otf}            % compact version (width 50)
\usepackage[nolig,weight=Light]{mpluscode-otf}  % Light, without ligatures
\usepackage[nott]{mpluscode-otf}                % only fontspec files + font families, no default monofont
```

Options:

| Option | Effect |
|---|---|
| `width=...` | width of the default monofont: `50` or `60` (default) |
| `weight=...` | weight of the default monofont: `Thin`, `ExtraLight`, `Light`, `Regular` (default), `Medium`, `SemiBold`, `Bold` |
| `nolig` (alias `noligatures`) | disables the ligatures (`Contextuals=AlternateOff`) |
| `stdmw` | standard `M`, `W`, `w` (`CharacterVariant=2`) |
| `nott` | does not set the default monofont (only fontspec files and families) |
| `scale=...` | scale (default `MatchLowercase`) |
| `StylisticSet`, `CharacterVariant`, `RawFeature` | other fontspec features |

Families (always defined): `\mpluscode`, `\mpluscodethin`, `\mpluscodeextralight`, `\mpluscodelight`, `\mpluscodemedium`, `\mpluscodesemibold`, `\mpluscodebold` (width chosen with `width`), and for a fixed width `\mpluscodefifty...` and `\mpluscodesixty...` (same weight names, e.g. `\mpluscodefiftylight`, `\mpluscodesixtybold`).

With fontspec only:

```latex
\usepackage{fontspec}
\setmonofont{MPLUSCodeLIGLatin60}[Scale=MatchLowercase]                          % width 60, ligatures
\setmonofont{MPLUSCodeLIGLatin50}[Scale=MatchLowercase,Contextuals=AlternateOff] % width 50, no ligatures
\setmonofont{MPLUSCodeLIGLatin60-Light}[Scale=MatchLowercase]
```

## License

Package files: LPPL 1.3 or later. Fonts: SIL Open Font License 1.1.  
Copyright 2026-2027 C. Pierquet  
E-mail: cpierquet (at) outlook (dot) fr

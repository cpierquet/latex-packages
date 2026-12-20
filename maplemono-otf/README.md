# maplemono-otf

Support of the **Maple Mono** fonts (v7.900, OpenType, 8 weights with true italics) for `LuaLaTeX` and `XeLaTeX`.

- Fonts: <https://github.com/subframe7536/maple-font>, SIL Open Font License 1.1.
- Fonts are **not** bundled: install the 16 OTF files (`MapleMono-Thin`, `-ExtraLight`, `-Light`, `-Regular`, `-Medium`, `-SemiBold`, `-Bold`, `-ExtraBold` and the matching `...Italic` files, `MapleMono-Italic` for Regular) or put them in a `fonts/` folder of your TeX tree.
- The version of the package follows the version of the fonts (7.900).

## Which build of the fonts?

Maple Mono is released in several builds (ligatures or not, hinted or not, with Nerd Font symbols...). This package targets the **OTF build with ligatures** (`config.json` with `"ligature": true`, features not frozen). The ligatures are in `calt`: active by default, switched off with `Contextuals=AlternateOff`. The same font files therefore serve both the "ligature" and "no ligature" versions.

## Files

- `tex/maplemono-otf.sty` : package
- `tex/MapleMono.fontspec` (Regular), `-Thin`, `-ExtraLight`, `-Light`, `-Medium`, `-SemiBold`, `-Bold`, `-ExtraBold` : with ligatures
- `tex/MapleMonoNoLIG.fontspec` (Regular), `-Thin`, ... `-ExtraBold` : without ligatures
- `doc/maplemono-otf-doc.tex` : documentation (`lualatex`)

Bold is mapped three weights further (limited to Bold): Thin to Regular, ExtraLight to Medium, Light to SemiBold, Regular/Medium/SemiBold/Bold to Bold, ExtraBold to ExtraBold. Italics use the real italic files of the matching weights.

## Usage

```latex
\usepackage{maplemono-otf}                      % default monofont = Regular, ligatures
\usepackage[nolig,weight=Light]{maplemono-otf}  % Light, no ligatures
\usepackage[nott]{maplemono-otf}                % only fontspec files + font families, no default monofont
```

| Option | Effect |
|---|---|
| `weight=...` | weight of the default monofont: `Thin`, `ExtraLight`, `Light`, `Regular` (default), `Medium`, `SemiBold`, `Bold`, `ExtraBold` |
| `nolig` (alias `noligatures`) | disables the ligatures (`Contextuals=AlternateOff`) |
| `zero` | slashed zero (`Numbers=SlashedZero`) |
| `nott` | does not set the default monofont (only fontspec files and families) |
| `scale=...` | scale (default `MatchLowercase`) |
| `StylisticSet`, `CharacterVariant`, `RawFeature` | other fontspec features |

Families (always defined): `\maplemono`, `\maplemonothin`, `\maplemonoextralight`, `\maplemonolight`, `\maplemonomedium`, `\maplemonosemibold`, `\maplemonobold`, `\maplemonoextrabold`.

With fontspec only:

```latex
\usepackage{fontspec}
\setmonofont{MapleMono}[Scale=MatchLowercase]         % ligatures
\setmonofont{MapleMonoNoLIG}[Scale=MatchLowercase]    % no ligatures
\setmonofont{MapleMono-Light}[Scale=MatchLowercase]
```

## Features of the fonts

`ss01`-`ss11` (ligature variants), `cv01`-`cv11`, `cv31`-`cv44`, `cv61`-`cv66` (shape variants), `zero`, plus `frac`, `numr`, `dnom`, `sups`, `subs`, `sinf`, `ordn`, `case`. See the project documentation for the details of each `cv`.

## License

Package files: LPPL 1.3 or later.

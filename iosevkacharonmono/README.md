# iosevkacharonmono

Support of the **Iosevka Charon Mono** fonts (v34.801) for `LuaLaTeX` and `XeLaTeX`, in the spirit of `cascadiamono-otf` and `intelonemono-otf`.

- Fonts: <https://github.com/jul-sh/iosevka-charon> (derivative of [Iosevka](https://github.com/be5invis/Iosevka)), SIL Open Font License 1.1.
- Fonts are **not** bundled: install the 8 TTF files (Light, Regular, Medium, Bold + italics) on your system or put them in a `fonts/` folder of your TeX tree.

## Features of the font

No ligatures (no `calt`/`liga`), no `ss01`–`ss20`, no `cv`. Available OpenType features: slashed zero (default), `onum`, `lnum`, `frac`, plus `NWID`/`WWID`, `TXTR`, `THND`, `APLF`, `MOSC` (accessible with `RawFeature`).

## Files

- `tex/iosevkacharonmono.sty` : package (option `scale`, default `MatchLowercase`)
- `tex/IosevkaCharonMono.fontspec` (Regular/Bold), `-Medium.fontspec` (Medium/Bold), `-Light.fontspec` (Light/Medium)
- `doc/iosevkacharonmono-doc.tex` : documentation (`lualatex`)

## Usage

```latex
\usepackage{fontspec}
\setmonofont{IosevkaCharonMono}[Scale=MatchLowercase]
```

or

```latex
\usepackage[scale=MatchLowercase]{iosevkacharonmono}
{\iosevkacharonmono Text} {\iosevkacharonmonomedium Text} {\iosevkacharonmonolight Text}
```

## License

Package files: LPPL 1.3 or later.

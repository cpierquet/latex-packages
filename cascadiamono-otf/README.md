# cascadiamono-otf

Support of the **Cascadia Code** / **Cascadia Mono** fonts (v2111.001, OpenType, 6 weights with real italics) for `LuaLaTeX` and `XeLaTeX`.

- Fonts: <https://github.com/microsoft/cascadia-code>, SIL Open Font License 1.1.
- Fonts are **not** bundled: install the 12 OTF files `CascadiaCode-<Weight>[Italic].otf` (ExtraLight, Light, SemiLight, Regular, SemiBold, Bold).
- The version of the package follows the version of the fonts (2111.001).

## Features of the fonts

- *Mono* = *Code* without the 104 coding ligatures (feature `calt` switched off with `Contextuals=AlternateOff`).
- `zero` (= `ss19`) slashed zero (the default zero is dotted), `ss02` (`~=` drawn as `!=`), `ss01` cursive `f` and `l` (italic only), `ss20` graphic control pictures, `case`, `frac`, `numr`, `dnom`, `sups`, `subs`, `sinf`, `ordn`.

## Files

- `tex/cascadiamono-otf.sty` : package
- `tex/CascadiaMono.fontspec`, `-ExtraLight`, `-Light`, `-SemiLight`, `-SemiBold`, `-Bold` : Mono, no ligatures
- `tex/cascadiacode.fontspec`, `-extralight`, `-light`, `-semilight`, `-semibold`, `-bold` : Code, ligatures
- `doc/cascadiamono-otf-doc.tex` : documentation (`lualatex`)

Bold is mapped two weights further (limited to Bold): ExtraLight to SemiLight, Light to Regular, SemiLight to SemiBold, Regular/SemiBold/Bold to Bold.

## Usage

```latex
\usepackage{cascadiamono-otf}                       % default monofont = Cascadia Mono, Regular
\usepackage[code,weight=Light]{cascadiamono-otf}    % Cascadia Code, Light, ligatures
\usepackage[nott]{cascadiamono-otf}                 % only the families, no default monofont
```

| Option | Effect |
|---|---|
| `weight=...` | `ExtraLight`, `Light`, `SemiLight`, `Regular` (default), `SemiBold`, `Bold` |
| `code` (alias `lig`) | Cascadia Code (ligatures) for the default monofont |
| `zero` | slashed zero (`Numbers=SlashedZero`) |
| `nott` | does not set the default monofont |
| `scale=...` | scale (default `MatchLowercase`) |
| `StylisticSet`, `RawFeature` | other fontspec features |

Families (always defined): `\cascadiamono`, `\cascadiamonoextralight`, `...light`, `...semilight`, `...semibold`, `...bold` (no ligatures) and `\cascadiacode`, `\cascadiacodeextralight`, ... (ligatures).

With fontspec only:

```latex
\usepackage{fontspec}
\setmonofont{CascadiaMono}[Scale=MatchLowercase]       % no ligatures
\setmonofont{cascadiacode}[Scale=MatchLowercase]       % ligatures
\setmonofont{CascadiaMono-Light}[Scale=MatchLowercase]
```

## License

Package files: LPPL 1.3 or later.

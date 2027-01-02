# fluentemoji

> A LaTeX package to use the Fluent UI Emoji of Microsoft (flat and high contrast styles, 1595 emojis) — Un package LaTeX pour utiliser les emojis Fluent UI de Microsoft (styles flat et high contrast, 1595 emojis)

---

## Installation

### Manual installation

1. Download the [repository](https://github.com/cpierquet/latex-packages/tree/main/fluentemoji) (click *Code > Download ZIP*, or clone it).
2. Place `fluentemoji.sty`, `fluentemoji-list.def`, `fluentemoji-all.pdf` and `fluentemoji-highcontrast-all.pdf` in a directory where LaTeX can find it, for example:
   - **TeX Live / Linux**: `~/texmf/tex/latex/fluentemoji/`
   - **MiKTeX / Windows**: `C:\Users\<user>\AppData\Roaming\MiKTeX\tex\latex\fluentemoji\`
   - **macOS (MacTeX)**: `~/Library/texmf/tex/latex/fluentemoji/`
3. Refresh the filename database:
   - TeX Live: `mktexlsr` or `texhash`
   - MiKTeX: `initexmf --update-fndb`

### Requirements

- Only the `graphicx` package is loaded (the key handling relies on `expl3`, part of the LaTeX kernel).
- A LaTeX kernel from October 2020 or later (TeX Live 2021 or later).
- Works with pdfLaTeX, LuaLaTeX and XeLaTeX.

---

## Quick start

```latex
\usepackage{fluentemoji}
```

```latex
Inline \fluentemoji{rocket} version, and \fluentemoji[height=2em]{rocket} a bigger one.
```

An emoji is called by its name (its English name, in lowercase, with hyphens). By default it has the size of the text and is aligned on the line; the size can be set with the `height` key, for example `\fluentemoji[height=2em]{rocket}`.
All the emoji names (and their page in the PDF files) are listed in the documentation.

Two styles are available, with the same page numbers. The default style is `flat` (colored, with fixed colors: `\textcolor` has no effect). The `highcontrast` style is monochrome and **follows the text color**. The style can be chosen for one emoji, or for the whole document:

```latex
\usepackage[highcontrast]{fluentemoji}                  % package option (or [flat], the default)
\fluentemojisetup{style=highcontrast}                   % at any time (global)
{\color{red}\fluentemoji[style=highcontrast]{rocket}}   % for one emoji
```

The border of the emojis (about 2 units on the 32 grid) can be cropped with the key `trim`, for one emoji or for the whole document:

```latex
\fluentemoji[trim=2]{rocket}       % for one emoji
\fluentemojidefaulttrim{2}         % at any time (global)
```

The list of the emojis can be skipped with the option `nolist` (then, an emoji is created by hand with its page):

```latex
\usepackage[nolist]{fluentemoji}
\defineFluentEmoji{1307}{star}
```

---

## Author & License

| | |
|---|---|
| **Author** | Cédric Pierquet |
| **Email** | cpierquet@outlook.fr |
| **License (package)** | Released under the [LaTeX Project Public License v1.3c](http://www.latex-project.org/lppl.txt) or later |
| **License (emojis)** | [MIT](https://github.com/microsoft/fluentui-emoji/blob/main/LICENSE) — © Microsoft Corporation (keep `LICENSE-fluentui-emoji.txt` with the emojis) |
| **Source** | https://github.com/microsoft/fluentui-emoji (flat and high contrast styles, default skin tone; the 3D and color styles and the skin tone variants are not included) |
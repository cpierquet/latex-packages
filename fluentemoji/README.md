# fluentemoji

> A LaTeX package to use the Fluent UI Emoji of Microsoft (flat style, 1595 emojis) — Un package LaTeX pour utiliser les emojis Fluent UI de Microsoft (style flat, 1595 emojis)

---

## Installation

### Manual installation

1. Download the [repository](https://github.com/cpierquet/latex-packages/tree/main/fluentemoji) (click *Code > Download ZIP*, or clone it).
2. Place `fluentemoji.sty`, `fluentemoji-list.def` and `fluentemoji-all.pdf` in a directory where LaTeX can find it, for example:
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

An emoji is called by its name (its English name, in lowercase, with hyphens). By default it has the size of the text and is aligned on the line.
The colors are fixed (flat style, default skin tone), so `\textcolor` has no effect on the emojis.
All the emoji names (and their page in `fluentemoji-all.pdf`) are listed in the documentation.

### Keys

```latex
\fluentemoji[height=...,strut=...,dstrut=...,trim=...]<includegraphics keys>{name}
```

| Key | Effect |
|---|---|
| `height` | `dauto` (default, height and depth of the reference characters), `auto` (height only), a length, or `height/depth` |
| `strut` | reference characters for `height=auto` (default `X`) |
| `dstrut` | reference characters for `height=dauto` (default `qX`) |
| `trim` | number of units of the 32 grid cropped on the 4 sides (default `0`) |

The default crop can be set once with `\fluentemojidefaulttrim{2}`.

### Option `nolist`

By default, the list of all the emojis is loaded (file `fluentemoji-list.def`). With the option `nolist`, it is not loaded, and only the emojis declared by hand are available, with their page in the PDF file:

```latex
\usepackage[nolist]{fluentemoji}
\defineFluentEmoji{1307}{star}  % page in fluentemoji-all.pdf
```

---

## Author & License

| | |
|---|---|
| **Author** | Cédric Pierquet |
| **Email** | cpierquet@outlook.fr |
| **License (package)** | Released under the [LaTeX Project Public License v1.3c](http://www.latex-project.org/lppl.txt) or later |
| **License (emojis)** | [MIT License](https://github.com/microsoft/fluentui-emoji/blob/main/LICENSE) (Microsoft Corporation) — keep `LICENSE-fluentui-emoji.txt` with the emojis |
| **Source** | Fluent UI Emoji — https://github.com/microsoft/fluentui-emoji (flat style, default skin tone; the 3D, color and high contrast styles and the skin tone variants are not included) |

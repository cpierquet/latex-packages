# fluentemoji

LaTeX package for the Fluent UI Emoji of Microsoft (https://github.com/microsoft/fluentui-emoji), flat style :
1595 emojis (default skin tone). The colors are fixed (no `\textcolor`).

- `\fluentemoji[height=...,strut=...,dstrut=...,trim=...]<includegraphics keys>{name}`
- `\fluentemojidefaulttrim{2}`
- option `[nolist]` : the list `fluentemoji-list.def` is not loaded, emojis are declared with `\defineFluentEmoji{page}{name}`

Files : `fluentemoji.sty`, `fluentemoji-list.def`, `fluentemoji-all.pdf` (1595 pages), `LICENSE-fluentui-emoji.txt` (MIT, to keep with the emojis).
Doc : `doc/fluentemoji-doc.tex` + `fluentemojibindings.tex` (generated).
Licences : package LPPL 1.3c or later ; emojis MIT (Microsoft Corporation). The 3D, color, high contrast styles and the skin tone variants are not included.

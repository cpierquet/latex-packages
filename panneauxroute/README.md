# PanneauxRoute 0.2.0

Panneaux de signalisation routière française, pour LaTeX (pdfLaTeX / LuaLaTeX / XeLaTeX).
Les dessins viennent du Cerema (PDF détourés), regroupés **par famille** dans des PDF fusionnés.

    \usepackage{PanneauxRoute}              % familles A, AB, AK, B, C, CE (+ X)
    \usepackage[all]{PanneauxRoute}         % toutes les familles
    \AffPanneau{A1a}   \AffPanneau[height=dauto]{B14_50}   \prVirDroit

Hauteurs : `height=<longueur>` (défaut 1.15cm), `auto`, `dauto`, `h/d` (manuel). Autres clés → `\includegraphics`.
Options : familles `A AB AK B C CE X`, `all`, `nolist`, `noalias`.
Les anciennes commandes `\prXxx` sont conservées (`PanneauxRoute-alias.def`).
`build_pr.py` régénère les PDF fusionnés depuis les PDF du Cerema.

Auteur.......: Cédric Pierquet  
email........: cpierquet@outlook.fr  
Licence......: Released under the LaTeX Project Public License v1.3c or later, see http://www.latex-project.org/lppl.txt  
Dessins......: Cerema, https://equipementsdelaroute.cerema.fr/ — Licence Ouverte 2.0 (Etalab), https://www.etalab.gouv.fr/licence-ouverte-open-licence/  
Source.......: Cerema. Fichiers modifiés (fond retiré, regroupés par famille, textes vectorisés pour C23 et SC8_19), décembre 2026.

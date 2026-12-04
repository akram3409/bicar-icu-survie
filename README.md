# BICAR-ICU : analyse de survie

Projet du module Data Science In Lab, Master 2 Statistique et Science des Données, Université de Montpellier (2026-2027).

Auteurs : Ines BAHRAOUI, Karam BENAMEUR, Akram EL MAHZOUM.
Encadrement : M. Amico, E. Brunel-Piccinini.

## Contexte clinique

BICAR-ICU est un essai randomisé, multicentrique et en ouvert, mené chez 400 patients de réanimation en acidose métabolique sévère. Il compare la prise en charge standard au bicarbonate de sodium. On étudie deux délais sur 28 jours : le délai jusqu'au décès et le délai jusqu'à la dialyse.

## Méthodologie

- Courbes de Kaplan-Meier par bras.
- Comparaison des bras : log-rank pour le décès, Peto-Peto pour la dialyse (courbes qui se croisent, peu de patients à risque à la fin).
- Modèles de Cox ajustés sur les facteurs de stratification (sepsis, âge, AKIN), après contrôle des risques proportionnels par le test de Schoenfeld.
- Pour la dialyse : analyse de sensibilité sur les 35 % de patients sans information, et discussion du décès comme risque concurrent.

## Résultats principaux

| | Contrôle | Bicarbonate | HR ajusté [IC 95 %] |
|:--|:--:|:--:|:--:|
| Survie à J28 | 26 % | 34 % | 0,70 [0,55 ; 0,88] |
| Sans dialyse à J28 (Kaplan-Meier) | 30 % | 66 % | 0,33 [0,19 ; 0,57] |

Le bicarbonate améliore la survie à 28 jours et diminue nettement le recours à la dialyse. Le résultat sur la dialyse est à lire avec prudence : 35 % de patients sans information sur la dialyse (sensibilité : HR 0,37), et le décès est un risque concurrent que Kaplan-Meier ne prend pas en compte.

## Arborescence

```
BICAR_ICU.Rmd / .pdf         analyses de l'affiche, commentées
poster_BICAR_ICU.tex / .pdf  affiche A1
figures/                     figures de l'affiche, produites par le Rmd
logos/, fonts/               logos et police des titres de l'affiche
DATA/                        données, sans les initiales des patients
```

## Reproduire les analyses

1. Installer les packages R : `dplyr`, `ggplot2`, `survival`, `survminer`, `cowplot`, `knitr`, `rmarkdown`.
2. Compiler `BICAR_ICU.Rmd` : on obtient `BICAR_ICU.pdf` et les quatre figures.
3. Compiler l'affiche, deux fois, depuis la racine : `xelatex poster_BICAR_ICU.tex` (packages LaTeX `tcolorbox` et `textpos` nécessaires).

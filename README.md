# BICAR-ICU : analyse de survie

Projet du module Data Science In Lab, Master 2 Statistique et Science des Données, Université de Montpellier (2026-2027).

Auteurs : Ines BAHRAOUI, Karam BENAMEUR, Akram EL MAHZOUM.
Encadrement : M. Amico, E. Brunel-Piccinini.

## Contexte clinique

BICAR-ICU est un essai randomisé, multicentrique et en ouvert, mené chez 400 patients de réanimation en acidose métabolique sévère. Il compare la prise en charge standard au bicarbonate de sodium. On étudie deux délais sur 28 jours : le délai jusqu'au décès et le délai jusqu'à la dialyse.

## Méthodologie

- Courbes de Kaplan-Meier par bras.
- Comparaison des bras : log-rank pour le décès, Peto-Peto pour la dialyse, avec corrections de Benjamini-Hochberg et de Bonferroni.
- Modèles de Cox ajustés sur les facteurs de stratification (sepsis, âge, AKIN), après contrôle des risques proportionnels par le test de Schoenfeld.
- Pour le décès, la proportionnalité est rejetée pour le bras : le suivi est découpé à J7.
- Pour la dialyse, le décès est un risque concurrent : on compare Kaplan-Meier et incidence cumulée (test de Gray).

## Résultats principaux

| | Contrôle | Bicarbonate | HR ajusté [IC 95 %] |
|:--|:--:|:--:|:--:|
| Survie à J7 | 45 % | 65 % | J0–J7 : 0,54 [0,40 ; 0,73] |
| Survie à J28 | 26 % | 34 % | J7–J28 : 1,10 [0,73 ; 1,64] |
| Sans dialyse à J28 (Kaplan-Meier) | 30 % | 66 % | 0,33 [0,19 ; 0,57] |

Le bénéfice sur la survie est précoce. Le résultat sur la dialyse est à lire avec prudence : essai en ouvert, 35 % de patients sans information sur la dialyse et décès en risque concurrent (incidence cumulée : 31 % contre 17 %).

## Arborescence

```
BICAR_ICU.Rmd / .pdf         analyse complète, commentée
poster_BICAR_ICU.tex / .pdf  affiche A1
figures/                     figures de l'affiche, produites par le Rmd
baposter.cls                 classe LaTeX de l'affiche
Template baposter/           modèle et logos
DATA/                        données (non versionnées)
```

## Reproduire les analyses

Les données de l'essai ne sont pas diffusées. Il faut placer les fichiers CSV dans `DATA/`.

1. Installer les packages R : `dplyr`, `ggplot2`, `survival`, `survminer`, `glmnet`, `cmprsk`, `cowplot`, `knitr`, `rmarkdown`.
2. Compiler `BICAR_ICU.Rmd` : on obtient `BICAR_ICU.pdf` et les quatre figures.
3. Compiler l'affiche, deux fois, depuis la racine : `xelatex poster_BICAR_ICU.tex`.

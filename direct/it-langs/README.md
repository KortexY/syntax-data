# it-langs — le corpus des langages, entrée directe

Le corpus des langages de programmation : une fiche YAML par langage
— 212 fiches à ce jour, le catalogue `_index.yaml` en tête. Né du
brouillon de la première chaîne (2026-11-04), il est inséré à la main
à `direct/it-langs/` : le savoir qui ne passe pas par la capture
(`kortex-pipeline-direct.instruct.md`). La copie que l'agent pica lit
vit au repo public du projet ; le corpus présent est la matière
première des notions.

## Une fiche, une entrée — une notion par langage

Le questionnement (la notion) est propre à chaque langage : la fiche
est l'entrée, la notion qui en résulte est la sienne —
`modules/notions/<slug>.md`, une par langage, jamais une notion pour
le corpus entier. Le découpage se lit à l'index : chaque langue du
catalogue `_index.yaml` est une entrée, et la fusion s'y consigne par
fiche (`merged`), jamais à la fiche.

## La fiche

La fiche porte les champs du schéma documenté au catalogue
(`name`, `first_appeared`, `era`, `status`, `paradigms`, `typing`,
`family`, `domains`…) — la matière du questionnement, pas le
questionnement lui-même : la notion questionne, le modèle en naît,
le compilé l'explique à la plateforme.

## La fraîcheur

Le corpus est un référentiel stable : l'échéance (`valid-until`) se
tranchera au premier passage — le projet la fixe à son mémo, un
référentiel stable peut en porter une longue. Les fiches nouvelles —
les langages à venir — entrent pareillement : une fiche, une entrée,
une notion.

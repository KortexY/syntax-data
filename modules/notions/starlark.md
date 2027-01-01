---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Starlark

Le sujet : Starlark — *the deterministic Python dialect of Bazel builds*. Le corpus le dit en ces termes : « Python's face with a build system's discipline: deterministic, hermetic, no I/O — the same inputs must give the same build, forever. »

Cette notion naît du corpus it-langs — la fiche `starlark`
(`.draft/it-langs/starlark.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Starlark » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the deterministic Python dialect of Bazel builds ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2015 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Google (Bazel team; Laurent Le Brun and Jon Brandvein prominent) ? Que doit-il à ses auteurs et à leur milieu (Google (France/USA)) ?
- Que sait-on de Starlark sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Starlark cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://bazel.build/rules/language : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted, side-effect-restricted for reproducibility » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic (frozen values after definition) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Bazel/build-system interpreter » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « dialect of Python » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « deterministic and hermetic for builds » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic (frozen values after definition) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Starlark, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted, side-effect-restricted for reproducibility » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Python (its surface), Bazel's build language needs : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Bazel's BUILD files across Google and the world, rules ecosystems : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « build-DSL family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « build configuration and rules » : quels problèmes y résout Starlark, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la configuration

- La configuration dans Starlark : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

## Ce qui reste à préciser

- La datation — « extracted from Google's Blaze/Bazel build system (which dates to ~2007) » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — build-DSL family, Python (its surface), Bazel's build language needs, Bazel's BUILD files across Google and the world — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

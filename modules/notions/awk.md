---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — AWK

Le sujet : AWK — *pattern-action one-liners that still run the world's pipelines*. Le corpus le dit en ces termes : « The original data-wrangling one-liner language: a program is a set of pattern-action pairs run over lines. »

Cette notion naît du corpus it-langs — la fiche `awk`
(`.draft/it-langs/awk.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « AWK » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « pattern-action one-liners that still run the world's pipelines ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1977 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Alfred Aho, Peter Weinberger and Brian Kernighan (Bell Labs) ? Que doit-il à ses auteurs et à leur milieu (Bell Labs (USA)) ?
- Que sait-on de AWK sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que AWK cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « interpreted » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic (untyped scalars coerced by context) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « interpreters in every Unix (gawk, mawk, busybox awk) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « pattern-action text processing » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic (untyped scalars coerced by context) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit AWK, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — SNOBOL's pattern spirit, sed's stream model, C syntax surface : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Perl (direct successor in spirit), JavaScript (loose typing flavor partly), one-liner culture : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Unix text-tool family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « report extraction » : quels problèmes y résout AWK, et qu'y perd-il ?
- Le domaine « log slicing » : quels problèmes y résout AWK, et qu'y perd-il ?
- Le domaine « CSV surgery » : quels problèmes y résout AWK, et qu'y perd-il ?
- Le domaine « data munging » : quels problèmes y résout AWK, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du motif

- Le motif dans AWK : que sait décrire une expression régulière — et où s'arrête son pouvoir ?
- Qu'est-ce que le motif demande à son moteur — et que lui doit-il ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Unix text-tool family, SNOBOL's pattern spirit, sed's stream model, C syntax surface — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Bourne Shell (sh)

Le sujet : Bourne Shell (sh) — *the Unix command language — composability as a culture*. Le corpus le dit en ces termes : « The command language that made composability a culture: pipelines of small programs, files as universal interface. »

Cette notion naît du corpus it-langs — la fiche `sh`
(`.draft/it-langs/sh.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Bourne Shell (sh) » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the Unix command language — composability as a culture ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1977 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Stephen Bourne (Bell Labs) ? Que doit-il à ses auteurs et à leur milieu (Bell Labs (USA)) ?
- Que sait-on de Bourne Shell (sh) sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Bourne Shell (sh) cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, string-valued, word-splitting semantics » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Unix process machinery: every construct spawns real programs » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative command language (pipelines, redirection, globs) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic, string-valued, word-splitting semantics » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Bourne Shell (sh), et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Thompson's earlier shells, the Unix tool philosophy : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — ksh, bash, zsh, POSIX sh — the whole shell culture : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « shell family (csh is the rival branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « system scripts » : quels problèmes y résout Bourne Shell (sh), et qu'y perd-il ?
- Le domaine « cron jobs » : quels problèmes y résout Bourne Shell (sh), et qu'y perd-il ?
- Le domaine « container entry points » : quels problèmes y résout Bourne Shell (sh), et qu'y perd-il ?
- Le domaine « portable glue » : quels problèmes y résout Bourne Shell (sh), et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle impératif

- L'impératif dans Bourne Shell (sh) : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle du shell

- Le shell dans Bourne Shell (sh) : qu'est-ce qu'un programme quand il orchestre d'autres programmes ?
- Que reste-t-il du langage quand les outils changent autour de lui ?

## Ce qui reste à préciser

- La datation — « shipped in Version 7 Unix (1979) » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — shell family (csh is the rival branch), Thompson's earlier shells, the Unix tool philosophy, ksh — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

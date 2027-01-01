---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Make

Le sujet : Make — *the original build graph DSL (1977)*. Le corpus le dit en ces termes : « The granddaddy of build languages: files, prerequisites and recipes in a declarative graph, with incremental rebuilds from timestamps. »

Cette notion naît du corpus it-langs — la fiche `make`
(`.draft/it-langs/make.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Make » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the original build graph DSL (1977) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1977 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Stuart Feldman (Bell Labs) ? Que doit-il à ses auteurs et à leur milieu (Bell Labs (USA)) ?
- Que sait-on de Make sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Make cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « interpreted by the make engine (executes recipes via the shell) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « n/a (targets, prerequisites, recipes) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the make program dispatching shell commands » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative rule/dependency language » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « n/a (targets, prerequisites, recipes) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Make, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted by the make engine (executes recipes via the shell) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — the .o/.c dependency problem of Unix development : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — every later build system: Ant's name, CMake generation, Ninja (as an accelerated backend), just : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « build-DSL family (ancestor of most build tools) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « build orchestration for C/C++ projects » : quels problèmes y résout Make, et qu'y perd-il ?
- Le domaine « LaTeX documents » : quels problèmes y résout Make, et qu'y perd-il ?
- Le domaine « sysadmin glue » : quels problèmes y résout Make, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans Make : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle du shell

- Le shell dans Make : qu'est-ce qu'un programme quand il orchestre d'autres programmes ?
- Que reste-t-il du langage quand les outils changent autour de lui ?

## Ce qui reste à préciser

- La datation — « written for Unix; shipped with PWB Unix and Version 7 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — build-DSL family (ancestor of most build tools), the .o/.c dependency problem of Unix development, every later build system: Ant's name, CMake generation — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Fortran

Le sujet : Fortran — *the first successful high-level language (1957), still the HPC workhorse*. Le corpus le dit en ces termes : « The first high-level language to succeed commercially: FORmula TRANslation, shipped for the IBM 704 in 1957 after Backus's team bet that compilation could approach hand-written assembly quality. »

Cette notion naît du corpus it-langs — la fiche `fortran`
(`.draft/it-langs/fortran.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Fortran » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the first successful high-level language (1957), still the HPC workhorse ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1957 (1950s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — John Backus and the IBM 704 team ? Que doit-il à ses auteurs et à leur milieu (IBM (USA)) ?
- Que sait-on de Fortran sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Fortran cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « gfortran (apt/homebrew), Intel ifx, LLVM flang » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://fortran-lang.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to native code by aggressively optimizing compilers » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong (with legacy numeric implicit conversions) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « native machine code (gfortran, flang, ifx); CUDA Fortran for GPUs; coarrays for parallelism » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « procedural » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « array-oriented (Fortran 90+) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « object-oriented (2003+) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong (with legacy numeric implicit conversions) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Fortran, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native code by aggressively optimizing compilers » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — IBM 704 assembly, the era's algebraic-notation efforts : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — PL/I, BASIC, Ratfor, MATLAB (array style) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Fortran family (independent root) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « numerical weather and climate » : quels problèmes y résout Fortran, et qu'y perd-il ?
- Le domaine « CFD » : quels problèmes y résout Fortran, et qu'y perd-il ?
- Le domaine « computational physics » : quels problèmes y résout Fortran, et qu'y perd-il ?
- Le domaine « the core of many supercomputer codes » : quels problèmes y résout Fortran, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du GPU

- Le GPU dans Fortran : que signifie écrire pour mille cœurs — et qu'est-ce que le modèle de programmation efface ?
- Où passe la frontière entre le langage et l'architecture — et qui la dessine ?

#### L'angle de la concurrence

- La concurrence dans Fortran : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle du tableau

- Le tableau dans Fortran : que change le fait de penser en tableaux — et où commence la difficulté ?
- Que doit savoir un programmeur pour écrire juste — et le langage le lui fait-il savoir ?

#### L'angle objet

- L'objet dans Fortran : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans Fortran : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle procédural

- La procédure dans Fortran : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

## Ce qui reste à préciser

- La datation — « first compiler delivered 1957; modern standard Fortran 2023 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Fortran family (independent root), IBM 704 assembly, the era's algebraic-notation efforts, PL/I — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

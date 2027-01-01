---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — R

Le sujet : R — *the language statisticians think in (New Zealand, 1993)*. Le corpus le dit en ces termes : « The statisticians' laboratory: vectors and data frames as native values, formulas as a mini-language, and a package universe that made reproducible analysis a profession. »

Cette notion naît du corpus it-langs — la fiche `r`
(`.draft/it-langs/r.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « R » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the language statisticians think in (New Zealand, 1993) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1993 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Ross Ihaka and Robert Gentleman (University of Auckland) ? Que doit-il à ses auteurs et à leur milieu (University of Auckland (New Zealand)) ?
- Que sait-on de R sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que R cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « r-project.org, RStudio/Posit; CRAN for packages » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://cran.r-project.org/manuals.html : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted, with compiled C/Fortran numerics underneath » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong-ish with coercion rules » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the R interpreter with BLAS/LAPACK and CRAN's 20,000 packages » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional-flavored » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « vectorized » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « statistical » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « deeply interactive » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong-ish with coercion rules » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit R, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted, with compiled C/Fortran numerics underneath » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — S (Bell Labs), Scheme (lexical scope choice) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Julia (explicitly positioned as its faster successor), the entire data-science statistics stack : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « S lineage (it is 'GNU S') with Scheme-inspired scoping » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « statistics » : quels problèmes y résout R, et qu'y perd-il ?
- Le domaine « bioinformatics » : quels problèmes y résout R, et qu'y perd-il ?
- Le domaine « academia » : quels problèmes y résout R, et qu'y perd-il ?
- Le domaine « data journalism (ggplot2) » : quels problèmes y résout R, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans R : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans R, et pourquoi le langage le garde-t-il ?

#### L'angle de l'interactivité

- L'interactivité dans R : que change le fait de parler au langage — et qu'est-ce que la session laisse derrière elle ?
- Qu'est-ce qu'un langage doit à sa session — et qu'est-ce qu'il doit au programme enregistré ?

#### L'angle des données

- Les données dans R : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « Ihaka & Gentleman 1993; R 1.0.0 2000; the tidyverse era from 2016 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — S lineage (it is 'GNU S') with Scheme-inspired scoping, S (Bell Labs), Scheme (lexical scope choice), Julia (explicitly positioned as its faster successor) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Bend

Le sujet : Bend — *auto-parallel functional code via interaction nets (2023)*. Le corpus le dit en ces termes : « The research bet that garbage collection and parallel scheduling are compiler problems: plain functions, automatically run on thousands of cores via interaction nets. »

Cette notion naît du corpus it-langs — la fiche `bend`
(`.draft/it-langs/bend.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Bend » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « auto-parallel functional code via interaction nets (2023) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2023 (2020s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — HigherOrderCO (research startup founded around optimal-reduction research) ? Que doit-il à ses auteurs et à leur milieu (HigherOrderCO (Brazil/remote)) ?
- Que sait-on de Bend sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Bend cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://github.com/HigherOrderCO/Bend : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to the HVM (Hypergraph Virtual Machine) exploiting interaction nets » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic-ish, functional » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the HVM runtime; GPU execution of functional programs » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « high-level functional whose compiler auto-parallelizes everything (HVM's optimal reduction) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic-ish, functional » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Bend, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to the HVM (Hypergraph Virtual Machine) exploiting interaction nets » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — interaction nets and optimal lambda reduction research : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the 'parallelism without thinking' research direction : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « functional-research frontier (lambda calculus as parallel machine) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « massively parallel workloads written as plain functional code » : quels problèmes y résout Bend, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du GPU

- Le GPU dans Bend : que signifie écrire pour mille cœurs — et qu'est-ce que le modèle de programmation efface ?
- Où passe la frontière entre le langage et l'architecture — et qui la dessine ?

#### L'angle de la concurrence

- La concurrence dans Bend : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle fonctionnel

- Le fonctionnel dans Bend : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Bend, et pourquoi le langage le garde-t-il ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — functional-research frontier (lambda calculus as parallel machine), interaction nets and optimal lambda reduction research, the 'parallelism without thinking' research direction — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

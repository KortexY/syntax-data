---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Fortress

Le sujet : Fortress — *Guy Steele's mathematical HPC moonshot*. Le corpus le dit en ces termes : « Guy Steele's moonshot: programs that look like real mathematics and parallelize themselves. »

Cette notion naît du corpus it-langs — la fiche `fortress`
(`.draft/it-langs/fortress.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Fortress » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Guy Steele's mathematical HPC moonshot ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2006 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Guy Steele's Sun Microsystems team (Eric Allen, ...) ? Que doit-il à ses auteurs et à leur milieu (Sun Microsystems (USA)) ?
- Que sait-on de Fortress sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « discontinued » : qu'est-ce que l'abandon d'un langage laisse derrière lui — du code, du savoir, des dettes ?
- Qui décide de la fin d'un langage — et que devient ce qui fut écrit en lui ?

## Ce qu'il exige

- L'exécution — « compiled to the JVM with parallel scheduling » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, with units and dimensions » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « JVM with its Fortress interpreter » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « parallel-by-default » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « mathematical-notation programming » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, with units and dimensions » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Fortress, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to the JVM with parallel scheduling » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Fortran's ambition, mathematical typesetting (its ASCII syntax could typeset itself) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — research on implicit parallelism and notation design : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « HPC research family (with Chapel and X10 as DARPA siblings) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « research » : quels problèmes y résout Fortress, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Fortress : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

## Ce qui reste à préciser

- La datation — « Sun's DARPA HPCS project; wound down after Oracle's acquisition (~2012-2017) » : quelle année faire foi, et pour quel événement ?
- Le statut « discontinued » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — HPC research family (with Chapel and X10 as DARPA siblings), Fortran's ambition, mathematical typesetting (its ASCII syntax could typeset itself), research on implicit parallelism and notation design — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

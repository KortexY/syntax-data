---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — REXX

Le sujet : REXX — *the mainframe's friendly scripting language*. Le corpus le dit en ces termes : « Cowlishaw's readable scripting language for VM/CMS: English-like control flow and string-first values. »

Cette notion naît du corpus it-langs — la fiche `rexx`
(`.draft/it-langs/rexx.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « REXX » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the mainframe's friendly scripting language ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1980 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Mike Cowlishaw (IBM UK) ? Que doit-il à ses auteurs et à leur milieu (IBM UK (UK)) ?
- Que sait-on de REXX sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient REXX, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- L'exécution — « interpreted » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, string-oriented » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « interpreters: Regina, ooRexx, IBM's z/VM REXX » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « procedural » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « human-readable scripting » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, string-oriented » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit REXX, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — EXEC and EXEC2 (VM's earlier command languages), readability goals : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — NetRexx, ooRexx, the macro language culture of IBM products (ISPF, ...) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « scripting family (parallel to the Unix shell world on mainframes) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « mainframe automation and macros » : quels problèmes y résout REXX, et qu'y perd-il ?
- Le domaine « OS/2 scripting » : quels problèmes y résout REXX, et qu'y perd-il ?
- Le domaine « educational use » : quels problèmes y résout REXX, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans REXX : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle impératif

- L'impératif dans REXX : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle procédural

- La procédure dans REXX : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle du shell

- Le shell dans REXX : qu'est-ce qu'un programme quand il orchestre d'autres programmes ?
- Que reste-t-il du langage quand les outils changent autour de lui ?

#### L'angle de l'enseignement

- L'enseignement dans REXX : qu'est-ce qu'un bon premier langage — et que dit le choix de REXX sur ceux qui l'apprennent ?
- Qu'est-ce que REXX enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- La datation — « designed from 1979; shipped with IBM VM/SP in the 1980s » : quelle année faire foi, et pour quel événement ?
- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — scripting family (parallel to the Unix shell world on mainframes), EXEC and EXEC2 (VM's earlier command languages), readability goals, NetRexx — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

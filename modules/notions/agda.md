---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Agda

Le sujet : Agda — *dependent types as everyday programming (Chalmers)*. Le corpus le dit en ces termes : « The proof assistant that treats theorem-proving as programming with better types: Unicode mixfix operators make its code look like the math it formalizes. »

Cette notion naît du corpus it-langs — la fiche `agda`
(`.draft/it-langs/agda.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Agda » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « dependent types as everyday programming (Chalmers) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1996 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Catarina Coquand (Agda 1); Ulf Norell (Agda 2), Chalmers community ? Que doit-il à ses auteurs et à leur milieu (Chalmers University (Sweden)) ?
- Que sait-on de Agda sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient Agda, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://agda.readthedocs.io/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « typechecked interactively in Emacs/VS Code; compiled via GHC extraction or its backends » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, dependent; interactive typechecking drives development » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Agda typechecker as the trusted kernel » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « dependently-typed » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « pure functional with mixfix operators (readable mathematics) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, dependent; interactive typechecking drives development » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Agda, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « typechecked interactively in Emacs/VS Code; compiled via GHC extraction or its backends » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — ML, Coq's ideas, constructive type theory : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Idris (its programming-oriented descendant), dependent-types teaching : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « proof-assistant family — the programming-first branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « research in dependent types » : quels problèmes y résout Agda, et qu'y perd-il ?
- Le domaine « verified programming pedagogy » : quels problèmes y résout Agda, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la preuve

- La preuve dans Agda : que signifie qu'un programme prouve — et qui vérifie le vérificateur ?
- Que coûte la preuve, et qu'achète-t-elle ?

#### L'angle fonctionnel

- Le fonctionnel dans Agda : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Agda, et pourquoi le langage le garde-t-il ?

#### L'angle des types dépendants

- Les types dépendants dans Agda : que gagne-t-on à faire tenir des valeurs dans les types — et que coûte cette précision ?
- Jusqu'où le type peut-il dire le programme — et où doit-il se taire ?

#### L'angle de l'interactivité

- L'interactivité dans Agda : que change le fait de parler au langage — et qu'est-ce que la session laisse derrière elle ?
- Qu'est-ce qu'un langage doit à sa session — et qu'est-ce qu'il doit au programme enregistré ?

#### L'angle de l'enseignement

- L'enseignement dans Agda : qu'est-ce qu'un bon premier langage — et que dit le choix de Agda sur ceux qui l'apprennent ?
- Qu'est-ce que Agda enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- La datation — « Agda 1 by Catarina Coquand 1996; the modern Agda 2 by Ulf Norell 2007 » : quelle année faire foi, et pour quel événement ?
- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — proof-assistant family — the programming-first branch, ML, Coq's ideas, constructive type theory — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

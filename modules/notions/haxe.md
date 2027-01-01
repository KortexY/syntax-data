---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Haxe

Le sujet : Haxe — *write once, transpile everywhere (Bordeaux, 2005)*. Le corpus le dit en ces termes : « The French game industry's answer to platform chaos: write once, transpile to eight targets including C++ and JavaScript. »

Cette notion naît du corpus it-langs — la fiche `haxe`
(`.draft/it-langs/haxe.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Haxe » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « write once, transpile everywhere (Bordeaux, 2005) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2005 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Nicolas Cannasse and Motion-Twin (Bordeaux) ? Que doit-il à ses auteurs et à leur milieu (Motion-Twin (France)) ?
- Que sait-on de Haxe sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Haxe cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://haxe.org/documentation/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « transpiled to JavaScript, JVM, C++, C#, PHP, Python, Lua (multi-target by design) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, with macros » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « one source language compiled onto many runtimes » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « multi-paradigm (OO, functional features) designed for cross-compilation » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong, with macros » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Haxe, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « transpiled to JavaScript, JVM, C++, C#, PHP, Python, Lua (multi-target by design) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — ActionScript/ECMAScript surface, OCaml (implementer culture), NekoVM (Cannasse's earlier VM) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — cross-platform game frameworks (Heaps.io — used by major indie titles), the HaxeFlixel ecosystem : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « transpiler-first family (its own branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « games » : quels problèmes y résout Haxe, et qu'y perd-il ?
- Le domaine « web tools » : quels problèmes y résout Haxe, et qu'y perd-il ?
- Le domaine « anything needing one codebase on many platforms » : quels problèmes y résout Haxe, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Haxe : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Haxe, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans Haxe : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle de la métaprogrammation

- La macro dans Haxe : que peut un programme qui écrit des programmes — et où s'arrête le raisonnable ?
- Qu'est-ce que la métaprogrammation rend lisible, et ce qu'elle rend invisible ?

#### L'angle du web

- Le web dans Haxe : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

#### L'angle du jeu

- Le jeu dans Haxe : que doit dire un langage au temps réel — et qu'est-ce que le cadre impose ?
- Qu'est-ce que le jeu pardonne au programme — et qu'est-ce qu'il ne pardonne jamais ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — transpiler-first family (its own branch), ActionScript/ECMAScript surface, OCaml (implementer culture), NekoVM (Cannasse's earlier VM) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

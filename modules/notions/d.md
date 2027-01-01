---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — D

Le sujet : D — *C++ rethought from a blank page (2001)*. Le corpus le dit en ces termes : « Walter Bright's 'what C++ would be if started over': full templates plus modules plus contracts, with garbage collection you can refuse. »

Cette notion naît du corpus it-langs — la fiche `d`
(`.draft/it-langs/d.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « D » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « C++ rethought from a blank page (2001) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2001 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Walter Bright (Digital Mars) ? Que doit-il à ses auteurs et à leur milieu (Digital Mars (USA)) ?
- Que sait-on de D sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient D, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://dlang.org/spec/spec.html : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to native machine code » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, with templates and compile-time function execution » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « LLVM or own backends; betterC mode for kernel-adjacent work » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « multi-paradigm systems: OO » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « templates » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « functional » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « contracts » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « memory-control options » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, with templates and compile-time function execution » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit D, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native machine code » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C++, C, Java/C# convenience features, Eiffel's contracts : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — a trail of systems-language experiments inspired by its ambition : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C lineage — the 'C++ rethought from scratch' branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « systems tooling » : quels problèmes y résout D, et qu'y perd-il ?
- Le domaine « finance back-ends » : quels problèmes y résout D, et qu'y perd-il ?
- Le domaine « gamedev experiments » : quels problèmes y résout D, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans D : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans D, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans D : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle du générique

- Le générique dans D : que paramètre-t-on — des types, des valeurs, des formes ?
- Que gagne-t-on à abstraire — et qu'est-ce que l'abstraction coûte à la lecture ?

#### L'angle du système

- Le système dans D : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

#### L'angle du jeu

- Le jeu dans D : que doit dire un langage au temps réel — et qu'est-ce que le cadre impose ?
- Qu'est-ce que le jeu pardonne au programme — et qu'est-ce qu'il ne pardonne jamais ?

## Ce qui reste à préciser

- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — C lineage — the 'C++ rethought from scratch' branch, C++, C, Java/C# convenience features — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

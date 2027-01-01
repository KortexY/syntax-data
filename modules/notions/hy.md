---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Hy

Le sujet : Hy — *Lisp on the Python runtime (2013)*. Le corpus le dit en ces termes : « Lisp's parentheses on Python's ecosystem: macros over the world's largest library universe. »

Cette notion naît du corpus it-langs — la fiche `hy`
(`.draft/it-langs/hy.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Hy » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Lisp on the Python runtime (2013) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2013 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Paul Tagliamonte and community ? Que doit-il à ses auteurs et à leur milieu (open source (USA)) ?
- Que sait-on de Hy sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient Hy, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://hylang.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to Python AST — runs everywhere Python does » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic (Python's) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « compiles to Python bytecode/AST » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « Lisp syntax over Python's semantics » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic (Python's) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Hy, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to Python AST — runs everywhere Python does » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Common Lisp/Scheme (surface), Python (body) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the Lisp-everywhere movement's Python entry : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Lisp family — the Python bridge » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « Python shops wanting Lisp flavor » : quels problèmes y résout Hy, et qu'y perd-il ?
- Le domaine « quick macros » : quels problèmes y résout Hy, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle ésotérique

- L'ésotérisme dans Hy : que prouve un langage qui ne sert pas — la limite, l'humour, la théorie ?
- Qu'est-ce qu'écrire un programme minimal révèle de la programmation elle-même ?

## Ce qui reste à préciser

- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Lisp family — the Python bridge, Common Lisp/Scheme (surface), Python (body), the Lisp-everywhere movement's Python entry — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

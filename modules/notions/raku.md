---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Raku

Le sujet : Raku — *Perl's long-gestated sibling (2015)*. Le corpus le dit en ces termes : « The fifteen-year redesign of Perl: grammars as objects, junctions as values, multiple paradigms as dialects. »

Cette notion naît du corpus it-langs — la fiche `raku`
(`.draft/it-langs/raku.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Raku » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Perl's long-gestated sibling (2015) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2015 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — the Perl 6/Raku design team (Larry Wall blessing the process) ? Que doit-il à ses auteurs et à leur milieu (Perl community (international)) ?
- Que sait-on de Raku sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient Raku, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://docs.raku.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to bytecode on MoarVM/JVM (with spesh JIT) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, gradual typing available » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « MoarVM runtime » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « multi-paradigm everything: OO » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « functional » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « grammars » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « lazy lists » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « junctions » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, gradual typing available » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Raku, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to bytecode on MoarVM/JVM (with spesh JIT) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Perl 5 (its heritage), Haskell/Ruby borrowings, Wall's linguistic philosophy : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — grammar-based parsing tooling, language-design lore : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Perl family — the rethought sibling » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « text wrangling » : quels problèmes y résout Raku, et qu'y perd-il ?
- Le domaine « parser authorship (its grammars are first-class) » : quels problèmes y résout Raku, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Raku : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Raku, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans Raku : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle du typage graduel

- Le typage graduel dans Raku : que se passe-t-il à la frontière du typé et du non typé ?
- Qu'est-ce que la migration vers plus de types révèle du code ancien ?

## Ce qui reste à préciser

- La datation — « began as 'Perl 6' in 2000; renamed Raku at Christmas 2019 — the long-gestated sibling of Perl 5 » : quelle année faire foi, et pour quel événement ?
- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Perl family — the rethought sibling, Perl 5 (its heritage), Haskell/Ruby borrowings, Wall's linguistic philosophy — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

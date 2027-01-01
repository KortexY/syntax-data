---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Lisp

Le sujet : Lisp — *the great laboratory of language ideas since 1958*. Le corpus le dit en ces termes : « The second-oldest high-level language still in use, born for AI research around the lambda calculus and list processing. »

Cette notion naît du corpus it-langs — la fiche `lisp`
(`.draft/it-langs/lisp.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Lisp » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the great laboratory of language ideas since 1958 ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1958 (1950s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — John McCarthy with Steve Russell and others (MIT) ? Que doit-il à ses auteurs et à leur milieu (MIT (USA)) ?
- Que sait-on de Lisp sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Lisp cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « dialect-dependent: SBCL, Clojure, Racket, Guile, Emacs Lisp » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://lisp-lang.org/learn/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted then compiled (LISP 1.5 mixed both); modern dialects compile to native or bytecode » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « originally IBM 704; today SBCL compiles to native, Clojure runs on JVM/CLR/JS » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « symbolic » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « imperative (multi-paradigm from birth) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Lisp, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted then compiled (LISP 1.5 mixed both); modern dialects compile to native or bytecode » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — IPL-V (Newell-Shaw-Simon) list processing, Church's lambda calculus : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Scheme, Common Lisp, Emacs Lisp, Clojure : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Lisp family (independent root) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « AI research » : quels problèmes y résout Lisp, et qu'y perd-il ?
- Le domaine « symbolic computation » : quels problèmes y résout Lisp, et qu'y perd-il ?
- Le domaine « macros and metaprogramming » : quels problèmes y résout Lisp, et qu'y perd-il ?
- Le domaine « CAD (AutoLISP) » : quels problèmes y résout Lisp, et qu'y perd-il ?
- Le domaine « editor tooling » : quels problèmes y résout Lisp, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Lisp : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Lisp, et pourquoi le langage le garde-t-il ?

#### L'angle impératif

- L'impératif dans Lisp : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de l'IA

- L'ère de l'IA dans Lisp : que devient un langage quand le modèle devient l'interlocuteur ?
- Qu'est-ce que l'IA change à la syntaxe — et qu'est-ce qu'elle ne changera pas ?

## Ce qui reste à préciser

- La datation — « McCCarthy's paper 1960; LISP I running 1959-60; the widely spread LISP 1.5 in 1962 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Lisp family (independent root), IPL-V (Newell-Shaw-Simon) list processing, Church's lambda calculus, Scheme — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

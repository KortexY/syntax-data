---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Common Lisp

Le sujet : Common Lisp — *the ANSI-unified Lisp with CLOS and unmatched macros*. Le corpus le dit en ces termes : « The treaty that ended the Lisp dialect wars: one ANSI language absorbing ZetaLisp's object system and Scheme's scoping, with the most powerful object system (CLOS) and macro system ever standardized. »

Cette notion naît du corpus it-langs — la fiche `common-lisp`
(`.draft/it-langs/common-lisp.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Common Lisp » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the ANSI-unified Lisp with CLOS and unmatched macros ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1984 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — the Common Lisp standardization committee (Guy Steele central; consolidating the Maclisp/ZetaLisp dialect wars) ? Que doit-il à ses auteurs et à leur milieu (US industry-academic consortium (Symbolics, DEC, CMU, ...)) ?
- Que sait-on de Common Lisp sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Common Lisp cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « SBCL (common.lisp), Quicklisp library manager » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://common-lisp.net/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to native code (with interactive redefinition) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong, with optional declarations » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « SBCL, CCL, ABCL (JVM), ECL engines » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « multi-paradigm Lisp: functional » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « object-oriented (CLOS) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « meta (macros) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong, with optional declarations » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Common Lisp, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native code (with interactive redefinition) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Maclisp, ZetaLisp/Lisp Machine Lisp, Scheme (lexical scope) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Clojure (partly), Julia's image, many DSLs built in CLOS : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Lisp family — the great dialect unification » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « AI (the 80s boom) » : quels problèmes y résout Common Lisp, et qu'y perd-il ?
- Le domaine « planning/scheduling (e.g., airline schedulers famously) » : quels problèmes y résout Common Lisp, et qu'y perd-il ?
- Le domaine « symbolic math » : quels problèmes y résout Common Lisp, et qu'y perd-il ?
- Le domaine « exploratory programming » : quels problèmes y résout Common Lisp, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Common Lisp : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Common Lisp, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans Common Lisp : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans Common Lisp : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de la métaprogrammation

- La macro dans Common Lisp : que peut un programme qui écrit des programmes — et où s'arrête le raisonnable ?
- Qu'est-ce que la métaprogrammation rend lisible, et ce qu'elle rend invisible ?

#### L'angle de l'interactivité

- L'interactivité dans Common Lisp : que change le fait de parler au langage — et qu'est-ce que la session laisse derrière elle ?
- Qu'est-ce qu'un langage doit à sa session — et qu'est-ce qu'il doit au programme enregistré ?

#### L'angle de l'IA

- L'ère de l'IA dans Common Lisp : que devient un langage quand le modèle devient l'interlocuteur ?
- Qu'est-ce que l'IA change à la syntaxe — et qu'est-ce qu'elle ne changera pas ?

## Ce qui reste à préciser

- La datation — « 'Common Lisp the Language' 1984; ANSI standard X3.226 in 1994 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Lisp family — the great dialect unification, Maclisp, ZetaLisp/Lisp Machine Lisp, Scheme (lexical scope) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

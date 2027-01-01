---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Standard ML

Le sujet : Standard ML — *the ML with a complete formal definition (1990)*. Le corpus le dit en ces termes : « The formally defined ML: a complete mathematical semantics — the language and its proof of soundness in one book. »

Cette notion naît du corpus it-langs — la fiche `standard-ml`
(`.draft/it-langs/standard-ml.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Standard ML » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the ML with a complete formal definition (1990) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1990 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Robin Milner, Mads Tofte, Robert Harper, David MacQueen (definition) ? Que doit-il à ses auteurs et à leur milieu (Edinburgh / CMU / Bell Labs axis) ?
- Que sait-on de Standard ML sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient Standard ML, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://smlfamily.github.io/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to native code » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, fully inferred » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « SML/NJ, MLton, Poly/ML compilers » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional with references and exceptions (impurity explicit and controlled) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong, fully inferred » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Standard ML, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native code » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Edinburgh ML (LCF) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — OCaml (sibling evolution), F#, typed proof assistants' metalanguages : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « ML family — the standardized branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « theorem provers (HOL, Isabelle's core) » : quels problèmes y résout Standard ML, et qu'y perd-il ?
- Le domaine « teaching rigorous FP » : quels problèmes y résout Standard ML, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Standard ML : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Standard ML, et pourquoi le langage le garde-t-il ?

#### L'angle de l'enseignement

- L'enseignement dans Standard ML : qu'est-ce qu'un bon premier langage — et que dit le choix de Standard ML sur ceux qui l'apprennent ?
- Qu'est-ce que Standard ML enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- La datation — « the Definition of Standard ML 1990; revised SML '97 » : quelle année faire foi, et pour quel événement ?
- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — ML family — the standardized branch, Edinburgh ML (LCF), OCaml (sibling evolution), F# — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

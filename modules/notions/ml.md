---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — ML

Le sujet : ML — *type inference was invented here (Edinburgh, 1973)*. Le corpus le dit en ces termes : « The Meta-Language of Milner's LCF prover, which invented practical type inference: you rarely write types, yet everything is checked. »

Cette notion naît du corpus it-langs — la fiche `ml`
(`.draft/it-langs/ml.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « ML » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « type inference was invented here (Edinburgh, 1973) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1973 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Robin Milner and colleagues (University of Edinburgh) ? Que doit-il à ses auteurs et à leur milieu (Edinburgh (UK)) ?
- Que sait-on de ML sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « historical » : que reste-t-il à étudier d'un langage historique — et à quoi sert-il encore ?
- Que conserve-t-on de ML : des programmes, des idées, une leçon — et lequel des trois pèse le plus ?

## Ce qu'il exige

- L'exécution — « compiled (to native or abstract machine code) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, inferred (polymorphic) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « LCF's metalanguage originally; descendants target native code » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional with imperative features » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « the birth of Hindley-Milner type inference » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, inferred (polymorphic) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit ML, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled (to native or abstract machine code) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Landin's ISWIM ideas, Lisp, the LCF theorem prover's needs : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Standard ML, OCaml, F#, Haskell (type-class-free core ideas) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « ML family (Standard ML, OCaml, F#, Haskell's typing partly) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « theorem provers » : quels problèmes y résout ML, et qu'y perd-il ?
- Le domaine « language research » : quels problèmes y résout ML, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans ML : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans ML, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans ML : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans ML : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

## Ce qui reste à préciser

- La datation — « the LCF implementation language; standardized as Standard ML in 1990 » : quelle année faire foi, et pour quel événement ?
- Le statut « historical » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — ML family (Standard ML, OCaml, F#, Haskell's typing partly), Landin's ISWIM ideas, Lisp, the LCF theorem prover's needs — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

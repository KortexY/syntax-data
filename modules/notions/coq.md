---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Coq

Le sujet : Coq — *proofs as programs — the French school of verified math (1989)*. Le corpus le dit en ces termes : « The French proof assistant where mathematics becomes typechecking: a proof is a program whose type is a theorem. »

Cette notion naît du corpus it-langs — la fiche `coq`
(`.draft/it-langs/coq.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Coq » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « proofs as programs — the French school of verified math (1989) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1989 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Thierry Coquand and Gerard Huet (INRIA), extended by the Coq community ? Que doit-il à ses auteurs et à leur milieu (INRIA (France)) ?
- Que sait-on de Coq sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Coq cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://coq.inria.fr/documentation : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « kernel typechecks proof terms; extraction to OCaml/Haskell/Scheme » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, dependent types — proofs are programs (Curry-Howard) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Coq/Rocq kernel's small trusted core; extracted programs run as native code » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « dependently-typed functional (Gallina) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « tactics as a separate proof language (Ltac, and later Ltac2/SSReflect) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, dependent types — proofs are programs (Curry-Howard) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Coq, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « kernel typechecks proof terms; extraction to OCaml/Haskell/Scheme » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Coquand's calculus of constructions, ML, de Bruijn's AUTOMATH lineage : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Agda, Lean, Idris, verified compilers (CompCert) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « proof-assistant family (the French school) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « formal verification of algorithms » : quels problèmes y résout Coq, et qu'y perd-il ?
- Le domaine « compilers » : quels problèmes y résout Coq, et qu'y perd-il ?
- Le domaine « mathematics » : quels problèmes y résout Coq, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la preuve

- La preuve dans Coq : que signifie qu'un programme prouve — et qui vérifie le vérificateur ?
- Que coûte la preuve, et qu'achète-t-elle ?

#### L'angle fonctionnel

- Le fonctionnel dans Coq : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Coq, et pourquoi le langage le garde-t-il ?

#### L'angle des types dépendants

- Les types dépendants dans Coq : que gagne-t-on à faire tenir des valeurs dans les types — et que coûte cette précision ?
- Jusqu'où le type peut-il dire le programme — et où doit-il se taire ?

## Ce qui reste à préciser

- La datation — « project from 1984 at INRIA; V1 1989; renamed Rocq in 2024-2025 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — proof-assistant family (the French school), Coquand's calculus of constructions, ML, de Bruijn's AUTOMATH lineage — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Lean

Le sujet : Lean — *the fast proof assistant where modern math digitizes (2013)*. Le corpus le dit en ces termes : « The proof assistant that made formalizing mathematics fast enough to be addictive: Mathlib grows like an open-source project, and Terence Tao's generation experiments in it. »

Cette notion naît du corpus it-langs — la fiche `lean`
(`.draft/it-langs/lean.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Lean » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the fast proof assistant where modern math digitizes (2013) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2013 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Leonardo de Moura (Microsoft Research, now Amazon) ? Que doit-il à ses auteurs et à leur milieu (Microsoft Research (USA)) ?
- Que sait-on de Lean sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Lean cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://lean-lang.org/documentation/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled by its own native compiler; the kernel typechecks proofs » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, dependent; proof terms elaborated incrementally » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « self-hosted toolchain (Lean 4 compiles Lean); WASM editor tooling » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « dependently-typed functional with imperative escape and metaprogramming-in-itself » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong, dependent; proof terms elaborated incrementally » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Lean, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled by its own native compiler; the kernel typechecks proofs » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Coq, Agda (traditions), de Moura's SMT-tool pragmatism (Z3) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Mathlib's million-line mathematics library, the digitization drives of modern research math : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « proof-assistant family — the fast newcomer » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « large-scale mathematics formalization » : quels problèmes y résout Lean, et qu'y perd-il ?
- Le domaine « verified programming » : quels problèmes y résout Lean, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la preuve

- La preuve dans Lean : que signifie qu'un programme prouve — et qui vérifie le vérificateur ?
- Que coûte la preuve, et qu'achète-t-elle ?

#### L'angle fonctionnel

- Le fonctionnel dans Lean : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Lean, et pourquoi le langage le garde-t-il ?

#### L'angle impératif

- L'impératif dans Lean : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de la métaprogrammation

- La macro dans Lean : que peut un programme qui écrit des programmes — et où s'arrête le raisonnable ?
- Qu'est-ce que la métaprogrammation rend lisible, et ce qu'elle rend invisible ?

#### L'angle des types dépendants

- Les types dépendants dans Lean : que gagne-t-on à faire tenir des valeurs dans les types — et que coûte cette précision ?
- Jusqu'où le type peut-il dire le programme — et où doit-il se taire ?

## Ce qui reste à préciser

- La datation — « Lean 3 (2017); Lean 4 (2021) rewrote itself in Lean; Mathlib explosion since 2020 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — proof-assistant family — the fast newcomer, Coq, Agda (traditions), de Moura's SMT-tool pragmatism (Z3) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

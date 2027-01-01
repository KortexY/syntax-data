---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — F#

Le sujet : F# — *functional-first .NET — the donor of async/await*. Le corpus le dit en ces termes : « OCaml's spirit on the .NET platform: pipelines, discriminated unions and units of measure inside the enterprise ecosystem. »

Cette notion naît du corpus it-langs — la fiche `f-sharp`
(`.draft/it-langs/f-sharp.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « F# » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « functional-first .NET — the donor of async/await ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2005 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Don Syme and colleagues (Microsoft Research, Cambridge UK) ? Que doit-il à ses auteurs et à leur milieu (Microsoft Research Cambridge (UK)) ?
- Que sait-on de F# sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que F# cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://fsharp.org/learn/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to CIL on .NET (with Fable transpilation to JavaScript) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, inferred (Hindley-Milner heritage) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the .NET runtime; Fable to JS; datasets-friendly tooling » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional-first with OO and imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « units of measure » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « async workflows » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, inferred (Hindley-Milner heritage) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit F#, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to CIL on .NET (with Fable transpilation to JavaScript) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — OCaml, Haskell (FP culture), .NET's object model : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — C#'s async/await and pattern matching (async came from F# research) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « ML family — the .NET branch (OCaml's sibling) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « finance modeling » : quels problèmes y résout F#, et qu'y perd-il ?
- Le domaine « domain modeling » : quels problèmes y résout F#, et qu'y perd-il ?
- Le domaine « scripting in .NET shops » : quels problèmes y résout F#, et qu'y perd-il ?
- Le domaine « data science » : quels problèmes y résout F#, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans F# : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle fonctionnel

- Le fonctionnel dans F# : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans F#, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans F# : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans F# : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de la modélisation

- La modélisation dans F# : que capture-t-elle du réel, et que laisse-t-elle dehors ?
- Le modèle précède-t-il le programme — ou n'est-il qu'une vue parmi les autres ?

#### L'angle des données

- Les données dans F# : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — ML family — the .NET branch (OCaml's sibling), OCaml, Haskell (FP culture), .NET's object model — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

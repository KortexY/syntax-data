---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Swift

Le sujet : Swift — *Objective-C's modern successor — protocols over classes (2014)*. Le corpus le dit en ces termes : « Lattner's post-LLVM gift to Apple: protocols and extensions over classes, optionals over nulls, and modern expressiveness over Objective-C's brackets. »

Cette notion naît du corpus it-langs — la fiche `swift`
(`.draft/it-langs/swift.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Swift » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Objective-C's modern successor — protocols over classes (2014) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2014 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Chris Lattner and Apple team ? Que doit-il à ses auteurs et à leur milieu (Apple (USA)) ?
- Que sait-on de Swift sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Swift cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « Xcode; swift.org toolchains for Linux/Windows » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.swift.org/documentation/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled via LLVM to native code » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, inferred, null-safety (optionals) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « LLVM; ARC memory management; Objective-C runtime interop » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « multi-paradigm: protocol-oriented OO » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « functional features » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « actor concurrency » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, inferred, null-safety (optionals) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Swift, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled via LLVM to native code » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Objective-C (platform), Rust (optionals flavor), Haskell/C# (protocol/generics taste), Python (surface feel partly) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Apple's whole application ecosystem, SwiftUI's declarative culture, server-side Swift : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Objective-C's successor — CLANG/LLVM family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « iOS/macOS apps » : quels problèmes y résout Swift, et qu'y perd-il ?
- Le domaine « system tools » : quels problèmes y résout Swift, et qu'y perd-il ?
- Le domaine « server frameworks (Vapor) » : quels problèmes y résout Swift, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Swift : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle fonctionnel

- Le fonctionnel dans Swift : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Swift, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans Swift : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle de la sûreté

- La sûreté dans Swift : contre quoi le langage protège-t-il — et à quelles libertés ?
- Qu'est-ce qu'un programme sûr — et qui en répond : le langage, l'outil, le programmeur ?

## Ce qui reste à préciser

- La datation — « WWDC 2014 reveal; open-sourced 2015; Swift 5 ABI stability 2019; Swift 6 strict concurrency 2024 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Objective-C's successor — CLANG/LLVM family, Objective-C (platform), Rust (optionals flavor), Haskell/C# (protocol/generics taste) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

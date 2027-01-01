---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Objective-C

Le sujet : Objective-C — *Smalltalk messages on a C skeleton — the language of early iPhone apps*. Le corpus le dit en ces termes : « Smalltalk messages grafted onto C: square-bracket selector calls over a C substrate. »

Cette notion naît du corpus it-langs — la fiche `objective-c`
(`.draft/it-langs/objective-c.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Objective-C » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Smalltalk messages on a C skeleton — the language of early iPhone apps ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1984 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Brad Cox and Tom Love (Stepstone) ? Que doit-il à ses auteurs et à leur milieu (Productivity Products International / Stepstone (USA)) ?
- Que sait-on de Objective-C sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « dormant » : qu'est-ce qui dort — le langage, ses outils, ses usages ?
- Qu'est-ce qui réveillerait Objective-C, et qu'est-ce que le réveil changerait ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « compiled to native code with a dynamic objc runtime » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static plus dynamic runtime (message sending, reflection) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « clang/LLVM; the objc_msgSend runtime » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « object-oriented (Smalltalk-style messaging) layered on C » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static plus dynamic runtime (message sending, reflection) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Objective-C, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native code with a dynamic objc runtime » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C, Smalltalk (message syntax) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Swift's runtime model and property naming culture, Apple's entire 2000s app ecosystem : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C + Smalltalk hybrid branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « macOS » : quels problèmes y résout Objective-C, et qu'y perd-il ?
- Le domaine « iOS » : quels problèmes y résout Objective-C, et qu'y perd-il ?
- Le domaine « NeXTSTEP apps » : quels problèmes y résout Objective-C, et qu'y perd-il ?
- Le domaine « the bridge era of mobile computing » : quels problèmes y résout Objective-C, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans Objective-C : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

## Ce qui reste à préciser

- La datation — « Cox & Love's Stepstone; adopted by NeXT 1988; Apple's main language 1996-2014 » : quelle année faire foi, et pour quel événement ?
- Le statut « dormant » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — C + Smalltalk hybrid branch, C, Smalltalk (message syntax), Swift's runtime model and property naming culture — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

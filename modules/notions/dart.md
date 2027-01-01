---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Dart

Le sujet : Dart — *the V8 team's language that found its calling in Flutter*. Le corpus le dit en ces termes : « Built in Aarhus by the V8 veteran team for 'structured web programming', it survived the browser wars' rejection by becoming Flutter's engine. »

Cette notion naît du corpus it-langs — la fiche `dart`
(`.draft/it-langs/dart.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Dart » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the V8 team's language that found its calling in Flutter ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2011 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Lars Bak and Kasper Lund (Google) ? Que doit-il à ses auteurs et à leur milieu (Google (Denmark's Aarhus roots)) ?
- Que sait-on de Dart sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Dart cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « dart.dev SDK; Flutter toolkit » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://dart.dev/guides : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « JIT for development hot-reload; AOT to native ARM/x64; or transpiled to JavaScript » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, sound » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Dart VM (JIT) and AOT snapshots; Flutter's rendering engine » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « OO-first with async/await » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « sound null safety » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « compilation strategies galore » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, sound » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Dart, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « JIT for development hot-reload; AOT to native ARM/x64; or transpiled to JavaScript » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Java's surface, web runtime needs, Strongtalk VM heritage (Bak's line) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Flutter applications — one codebase on iOS/Android/web/desktop : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C-syntax family built for the web era » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « mobile and cross-platform apps (Flutter) » : quels problèmes y résout Dart, et qu'y perd-il ?
- Le domaine « web targets » : quels problèmes y résout Dart, et qu'y perd-il ?
- Le domaine « command-line tools » : quels problèmes y résout Dart, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Dart : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle objet

- L'objet dans Dart : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle de la sûreté

- La sûreté dans Dart : contre quoi le langage protège-t-il — et à quelles libertés ?
- Qu'est-ce qu'un programme sûr — et qui en répond : le langage, l'outil, le programmeur ?

#### L'angle du web

- Le web dans Dart : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « announced GOTO 2011 (Lars Bak's team); Dart 2 with sound typing 2018 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — C-syntax family built for the web era, Java's surface, web runtime needs, Strongtalk VM heritage (Bak's line) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

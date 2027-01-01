---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — JavaScript

Le sujet : JavaScript — *ten days of design, thirty years of world domination*. Le corpus le dit en ces termes : « The accidental universal language: built in ten days for web pages, driven by the browser monopoly into every device on Earth. »

Cette notion naît du corpus it-langs — la fiche `javascript`
(`.draft/it-langs/javascript.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « JavaScript » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « ten days of design, thirty years of world domination ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1995 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Brendan Eich (Netscape) ? Que doit-il à ses auteurs et à leur milieu (Netscape Communications (USA)) ?
- Que sait-on de JavaScript sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que JavaScript cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « any browser console; Node.js / Deno for servers » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://developer.mozilla.org/docs/Web/JavaScript : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted and JIT-compiled by engines (V8, SpiderMonkey, JavaScriptCore) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, weak coercions (the famous '==' table), structural » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « JS engines (V8) — and beyond the browser: Node.js servers, Deno, edge runtimes » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « multi-paradigm: prototype-based object orientation » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « functional (closures, first-class functions) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « event-driven » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, weak coercions (the famous '==' table), structural » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit JavaScript, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted and JIT-compiled by engines (V8, SpiderMonkey, JavaScriptCore) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Self (prototypes), Scheme (closures, first-class functions), Java (surface syntax, marketing name) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — TypeScript, CoffeeScript, and the entire web platform : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Scheme + Self soul in a Java-named, C-shaped body » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « the web client (all of it) » : quels problèmes y résout JavaScript, et qu'y perd-il ?
- Le domaine « servers (Node) » : quels problèmes y résout JavaScript, et qu'y perd-il ?
- Le domaine « tooling (Electron apps) » : quels problèmes y résout JavaScript, et qu'y perd-il ?
- Le domaine « scripting everywhere » : quels problèmes y résout JavaScript, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans JavaScript : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle fonctionnel

- Le fonctionnel dans JavaScript : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans JavaScript, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans JavaScript : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle du web

- Le web dans JavaScript : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « famously prototyped in ten days at Netscape; standardized as ECMAScript since 1997; ES6/ES2015 revolution » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Scheme + Self soul in a Java-named, C-shaped body, Self (prototypes), Scheme (closures, first-class functions), Java (surface syntax, marketing name) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

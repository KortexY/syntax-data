---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — JSX

Le sujet : JSX — *markup inside JavaScript — the UI notation wars' winner (2014)*. Le corpus le dit en ces termes : « HTML hand-dropped into JavaScript: markup as expressions that become function calls. »

Cette notion naît du corpus it-langs — la fiche `jsx`
(`.draft/it-langs/jsx.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « JSX » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « markup inside JavaScript — the UI notation wars' winner (2014) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2014 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Facebook React team (Jordan Walke's earlier ideas; JSX popularized with React's open-sourcing 2013-2015) ? Que doit-il à ses auteurs et à leur milieu (Facebook/Meta (USA)) ?
- Que sait-on de JSX sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que JSX cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « transpiled away to JavaScript createElement calls » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static when used in TypeScript (.tsx) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Babel/esbuild/SWC transpilers to React or other render calls » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « syntax extension: HTML-like expressions that compile to function calls » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static when used in TypeScript (.tsx) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit JSX, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « transpiled away to JavaScript createElement calls » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — PHP/JSP template interleaving, XML literals in ECMAScript proposals (E4X) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Vue's templates (counter-culture), Solid/ Qwik's JSX variants, MDX : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « embedded-markup family (the EJS/JSX branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « UI components — the industry's dominant front-end notation » : quels problèmes y résout JSX, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du balisage

- Le balisage dans JSX : que structure-t-il, et qui le transforme — navigateur, générateur, œil humain ?
- Quelle sémantique le balisage porte-t-il, et laquelle lui manque ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — embedded-markup family (the EJS/JSX branch), PHP/JSP template interleaving, XML literals in ECMAScript proposals (E4X), Vue's templates (counter-culture) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — TypeScript

Le sujet : TypeScript — *JavaScript wearing a type system — and conquering the web (2012)*. Le corpus le dit en ces termes : « Hejlsberg's second empire: JavaScript with a structural type system that erases at runtime. »

Cette notion naît du corpus it-langs — la fiche `typescript`
(`.draft/it-langs/typescript.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « TypeScript » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « JavaScript wearing a type system — and conquering the web (2012) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2012 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Microsoft (Anders Hejlsberg, Steve Lucco and Luke Hoban) ? Que doit-il à ses auteurs et à leur milieu (Microsoft (USA)) ?
- Que sait-on de TypeScript sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que TypeScript cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « npm i -g typescript; tsc --init; or try typescriptlang.org/play » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.typescriptlang.org/docs/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « transpiled to JavaScript (tsc; erased types, downleveled syntax) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, structural, gradual (types erase at runtime) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « compiles away to JavaScript — the type system is a static layer only » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « typed superset of JavaScript: OO + functional types » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « gradual adoption » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, structural, gradual (types erase at runtime) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit TypeScript, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « transpiled to JavaScript (tsc; erased types, downleveled syntax) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — JavaScript (its substrate), C# type design taste (Hejlsberg) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the entire modern web stack: frameworks, Node tooling, editors' tool APIs : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « JavaScript family — the typed layer » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « large-scale web applications » : quels problèmes y résout TypeScript, et qu'y perd-il ?
- Le domaine « libraries » : quels problèmes y résout TypeScript, et qu'y perd-il ?
- Le domaine « Node services » : quels problèmes y résout TypeScript, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans TypeScript : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans TypeScript, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans TypeScript : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle du typage graduel

- Le typage graduel dans TypeScript : que se passe-t-il à la frontière du typé et du non typé ?
- Qu'est-ce que la migration vers plus de types révèle du code ancien ?

#### L'angle du web

- Le web dans TypeScript : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « public October 2012; Anders Hejlsberg again; strict mode revolution ~2016+ » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — JavaScript family — the typed layer, JavaScript (its substrate), C# type design taste (Hejlsberg), the entire modern web stack: frameworks — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

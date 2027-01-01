---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Racket

Le sujet : Racket — *the language for making languages (2010)*. Le corpus le dit en ces termes : « The programmable programming language: a Scheme that grew language-building machinery (#lang) as its core feature. »

Cette notion naît du corpus it-langs — la fiche `racket`
(`.draft/it-langs/racket.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Racket » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the language for making languages (2010) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2010 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — PLT group (Matthias Felleisen, Robby Findler, Matthew Flatt, Shriram Krishnamurthi) ? Que doit-il à ses auteurs et à leur milieu (Northeastern University / Utah (USA)) ?
- Que sait-on de Racket sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Racket cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://docs.racket-lang.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to native or bytecode on its runtime » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong, contracts as values » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Racket runtime + DrRacket IDE; #lang modules as new languages » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional-first Scheme dialect » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « THE language-creation language (#lang planet) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong, contracts as values » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Racket, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native or bytecode on its runtime » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Scheme (its former self), PLT research agenda : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — How to Design Programs pedagogy, typed racket, language-workbench thinking : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Lisp family — the pedagogy-and-macros branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « teaching » : quels problèmes y résout Racket, et qu'y perd-il ?
- Le domaine « language research » : quels problèmes y résout Racket, et qu'y perd-il ?
- Le domaine « scripting » : quels problèmes y résout Racket, et qu'y perd-il ?
- Le domaine « DSL creation » : quels problèmes y résout Racket, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Racket : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Racket, et pourquoi le langage le garde-t-il ?

#### L'angle de la métaprogrammation

- La macro dans Racket : que peut un programme qui écrit des programmes — et où s'arrête le raisonnable ?
- Qu'est-ce que la métaprogrammation rend lisible, et ce qu'elle rend invisible ?

#### L'angle de l'enseignement

- L'enseignement dans Racket : qu'est-ce qu'un bon premier langage — et que dit le choix de Racket sur ceux qui l'apprennent ?
- Qu'est-ce que Racket enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- La datation — « PLT Scheme from 1995; renamed Racket in 2010 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Lisp family — the pedagogy-and-macros branch, Scheme (its former self), PLT research agenda, How to Design Programs pedagogy — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

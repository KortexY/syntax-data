---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Hack

Le sujet : Hack — *PHP typed in flight — Meta's retrofit (2014)*. Le corpus le dit en ces termes : « The answer to 'how do you type one of the world's largest PHP codebases without stopping': gradual typing on the existing runtime. »

Cette notion naît du corpus it-langs — la fiche `hack`
(`.draft/it-langs/hack.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Hack » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « PHP typed in flight — Meta's retrofit (2014) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2014 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Facebook/Meta engineering (Julien Verlaguet, ...) ? Que doit-il à ses auteurs et à leur milieu (Facebook/Meta (USA)) ?
- Que sait-on de Hack sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Hack cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « compiled to HHVM bytecode » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static when annotated (the migration story is the point), strong-ish » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « HHVM runtime » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « gradually-typed PHP dialect: OO » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « generics » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « async » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static when annotated (the migration story is the point), strong-ish » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Hack, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to HHVM bytecode » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — PHP (its base), Java/C# type discipline : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the proof that giant PHP estates can be typed incrementally : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « PHP family — the typed industrial branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « Meta's own web estate » : quels problèmes y résout Hack, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Hack : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle objet

- L'objet dans Hack : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle du générique

- Le générique dans Hack : que paramètre-t-on — des types, des valeurs, des formes ?
- Que gagne-t-on à abstraire — et qu'est-ce que l'abstraction coûte à la lecture ?

#### L'angle du typage graduel

- Le typage graduel dans Hack : que se passe-t-il à la frontière du typé et du non typé ?
- Qu'est-ce que la migration vers plus de types révèle du code ancien ?

#### L'angle du web

- Le web dans Hack : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — PHP family — the typed industrial branch, PHP (its base), Java/C# type discipline, the proof that giant PHP estates can be typed incrementally — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

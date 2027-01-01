---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — jq

Le sujet : jq — *the sed of JSON — functional filters in a pipe (2012)*. Le corpus le dit en ces termes : « sed for JSON: a tiny functional language where filters stream, select and reshape documents. »

Cette notion naît du corpus it-langs — la fiche `jq`
(`.draft/it-langs/jq.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « jq » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the sed of JSON — functional filters in a pipe (2012) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2012 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Stephen Dolan ? Que doit-il à ses auteurs et à leur milieu (University of Cambridge (UK)) ?
- Que sait-on de jq sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que jq cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://jqlang.github.io/jq/manual/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted by the jq binary » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, JSON-typed » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the jq interpreter (and its clones) in every ops toolbox » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional stream language over JSON (filters composed by pipes) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic, JSON-typed » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit jq, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted by the jq binary » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — sed/awk pipeline culture, functional combinators : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — API wrangling one-liners, gojq/yeq siblings, Nushell's structured spirit : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « text-processing family — the JSON branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « JSON surgery on the command line » : quels problèmes y résout jq, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans jq : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans jq, et pourquoi le langage le garde-t-il ?

#### L'angle de la sérialisation

- La sérialisation dans jq : que préserve-t-elle d'une valeur, et qu'est-ce qui se perd en chemin ?
- Qu'est-ce qu'un format lisible — et à qui la lisibilité sert-elle ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — text-processing family — the JSON branch, sed/awk pipeline culture, functional combinators, API wrangling one-liners — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

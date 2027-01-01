---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Regular Expressions

Le sujet : Regular Expressions — *the sixty-year-old pattern mini-language inside every tool*. Le corpus le dit en ces termes : « A compact pattern notation born from Kleene's 1951 algebra of regular sets and made practical by Ken Thompson in 1968. »

Cette notion naît du corpus it-langs — la fiche `regex`
(`.draft/it-langs/regex.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Regular Expressions » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the sixty-year-old pattern mini-language inside every tool ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1968 (1960s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Stephen Kleene (theory); Ken Thompson (first practical implementation) ? Que doit-il à ses auteurs et à leur milieu (Bell Labs lineage (theory from the mathematics community)) ?
- Que sait-on de Regular Expressions sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Regular Expressions cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.regular-expressions.info/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « evaluated by regex engines (compiled to automata or backtracking interpreters) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « n/a (pattern notation over text) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « compiled inside host languages' regex engines » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative pattern notation » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « n/a (pattern notation over text) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Regular Expressions, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by regex engines (compiled to automata or backtracking interpreters) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Kleene algebra, early editor search commands : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — every text tool: ed, sed, grep, awk : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « pattern-matching line (SNOBOL patterns are a cousin with different machinery) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « text search and replacement » : quels problèmes y résout Regular Expressions, et qu'y perd-il ?
- Le domaine « lexical analysis » : quels problèmes y résout Regular Expressions, et qu'y perd-il ?
- Le domaine « log mining » : quels problèmes y résout Regular Expressions, et qu'y perd-il ?
- Le domaine « validation » : quels problèmes y résout Regular Expressions, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans Regular Expressions : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle du motif

- Le motif dans Regular Expressions : que sait décrire une expression régulière — et où s'arrête son pouvoir ?
- Qu'est-ce que le motif demande à son moteur — et que lui doit-il ?

## Ce qui reste à préciser

- La datation — « Kleene's regular sets 1951; Thompson's QED implementation 1968; spread via ed/grep/awk » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — pattern-matching line (SNOBOL patterns are a cousin with different machinery), Kleene algebra, early editor search commands, every text tool: ed — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

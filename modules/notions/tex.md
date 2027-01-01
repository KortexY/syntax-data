---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — TeX

Le sujet : TeX — *the typesetting language that fixed mathematics on paper*. Le corpus le dit en ces termes : « Knuth's typesetting language, written because his Art of Computer Programming looked ugly in galley proofs. »

Cette notion naît du corpus it-langs — la fiche `tex`
(`.draft/it-langs/tex.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « TeX » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the typesetting language that fixed mathematics on paper ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1978 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Donald Knuth (Stanford) ? Que doit-il à ses auteurs et à leur milieu (Stanford (USA)) ?
- Que sait-on de TeX sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que TeX cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://tug.org/begin.html : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « executed by the TeX typesetting engine (macro expansion + page building) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « untyped token streams » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the TeX engine (tex, pdftex, xetex, luatex) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « macro expansion language (Turing-complete) plus typesetting markup » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « untyped token streams » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit TeX, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « executed by the TeX typesetting engine (macro expansion + page building) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — the state of mathematical typesetting Knuth found unacceptable : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — LaTeX, ConTeXt, and the entire scholarly publishing workflow : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « typesetting family (TeX → LaTeX, ConTeXt) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « mathematical and scientific typesetting » : quels problèmes y résout TeX, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la métaprogrammation

- La macro dans TeX : que peut un programme qui écrit des programmes — et où s'arrête le raisonnable ?
- Qu'est-ce que la métaprogrammation rend lisible, et ce qu'elle rend invisible ?

#### L'angle du balisage

- Le balisage dans TeX : que structure-t-il, et qui le transforme — navigateur, générateur, œil humain ?
- Quelle sémantique le balisage porte-t-il, et laquelle lui manque ?

## Ce qui reste à préciser

- La datation — « rewritten as TeX82; still the typesetting engine under everything » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — typesetting family (TeX → LaTeX, ConTeXt), the state of mathematical typesetting Knuth found unacceptable, LaTeX, ConTeXt — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — dc

Le sujet : dc — *the oldest Unix language still alive — RPN forever*. Le corpus le dit en ces termes : « The desk calculator: a tiny reverse-Polish stack language that is the oldest language still shipped with every Unix. »

Cette notion naît du corpus it-langs — la fiche `dc`
(`.draft/it-langs/dc.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « dc » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the oldest Unix language still alive — RPN forever ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1969 (1960s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Bell Labs (commonly attributed to Robert Morris Sr.) ? Que doit-il à ses auteurs et à leur milieu (Bell Labs (USA)) ?
- Que sait-on de dc sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient dc, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- L'exécution — « interpreted » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « untyped (arbitrary-precision numbers; macros as strings) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « part of the Unix userland; own arbitrary-precision arithmetic engine » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « stack-based (reverse-Polish) command language » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « untyped (arbitrary-precision numbers; macros as strings) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit dc, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — reverse-Polish calculator practice : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — bc (built on top of dc), HP's RPN calculators, Forth's stack spirit : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « stack-calculator line (grandfather of RPN culture; cousin of Forth) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « arbitrary-precision arithmetic in shell one-liners » : quels problèmes y résout dc, et qu'y perd-il ?
- Le domaine « esoteric code golf » : quels problèmes y résout dc, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle ésotérique

- L'ésotérisme dans dc : que prouve un langage qui ne sert pas — la limite, l'humour, la théorie ?
- Qu'est-ce qu'écrire un programme minimal révèle de la programmation elle-même ?

#### L'angle de la pile

- La pile dans dc : que devient le programme quand tout est pile — et que gagne-t-on à cette discipline ?
- Qu'est-ce que la notation polonaise inversée change à la lecture — et à qui la lecture doit-elle servir ?

#### L'angle de la métaprogrammation

- La macro dans dc : que peut un programme qui écrit des programmes — et où s'arrête le raisonnable ?
- Qu'est-ce que la métaprogrammation rend lisible, et ce qu'elle rend invisible ?

## Ce qui reste à préciser

- La datation — « Bell Labs, early Unix era; exact attribution is debated » : quelle année faire foi, et pour quel événement ?
- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — stack-calculator line (grandfather of RPN culture; cousin of Forth), reverse-Polish calculator practice, bc (built on top of dc), HP's RPN calculators — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

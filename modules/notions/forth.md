---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Forth

Le sujet : Forth — *the minimalist stack language that flew to space*. Le corpus le dit en ces termes : « Chuck Moore's two-stack interactive language: programs are dictionaries of new 'words' built from old ones, with almost no syntax at all. »

Cette notion naît du corpus it-langs — la fiche `forth`
(`.draft/it-langs/forth.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Forth » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the minimalist stack language that flew to space ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1970 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Charles H. Moore ? Que doit-il à ses auteurs et à leur milieu (USA (national radio astronomy observatory work, then independents)) ?
- Que sait-on de Forth sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Forth cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.forth.com/starting-forth/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted with incremental compilation to threaded code » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « untyped (cells on a stack; type discipline is the programmer's) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « tiny threaded-code kernels on bare metal; famously small footprints » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « stack-based » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « concatenative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « interactive » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « extensible (words define words) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « untyped (cells on a stack; type discipline is the programmer's) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Forth, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted with incremental compilation to threaded code » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — dc and RPN calculator practice : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — PostScript (stack style), Factor, Joy, the embedded world's minimalism : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « stack/concatenative family (with dc as forerunner) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « embedded systems » : quels problèmes y résout Forth, et qu'y perd-il ?
- Le domaine « astronomy instruments » : quels problèmes y résout Forth, et qu'y perd-il ?
- Le domaine « spacecraft (NASA probes) » : quels problèmes y résout Forth, et qu'y perd-il ?
- Le domaine « Open Firmware (Apple PowerPC era) » : quels problèmes y résout Forth, et qu'y perd-il ?
- Le domaine « printers » : quels problèmes y résout Forth, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle ésotérique

- L'ésotérisme dans Forth : que prouve un langage qui ne sert pas — la limite, l'humour, la théorie ?
- Qu'est-ce qu'écrire un programme minimal révèle de la programmation elle-même ?

#### L'angle de la pile

- La pile dans Forth : que devient le programme quand tout est pile — et que gagne-t-on à cette discipline ?
- Qu'est-ce que la notation polonaise inversée change à la lecture — et à qui la lecture doit-elle servir ?

#### L'angle de l'interactivité

- L'interactivité dans Forth : que change le fait de parler au langage — et qu'est-ce que la session laisse derrière elle ?
- Qu'est-ce qu'un langage doit à sa session — et qu'est-ce qu'il doit au programme enregistré ?

#### L'angle du système

- Le système dans Forth : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — stack/concatenative family (with dc as forerunner), dc and RPN calculator practice, PostScript (stack style), Factor — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

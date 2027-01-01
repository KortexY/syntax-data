---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — PostScript

Le sujet : PostScript — *the stack language that ran inside every laser printer*. Le corpus le dit en ces termes : « The language printers actually ran: pages described as Forth-style stack programs drawing with Bezier curves. »

Cette notion naît du corpus it-langs — la fiche `postscript`
(`.draft/it-langs/postscript.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « PostScript » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the stack language that ran inside every laser printer ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1982 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — John Warnock and Chuck Geschke (Adobe), evolving Warnock's earlier JaM work ? Que doit-il à ses auteurs et à leur milieu (Adobe (USA)) ?
- Que sait-on de PostScript sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « dormant » : qu'est-ce qui dort — le langage, ses outils, ses usages ?
- Qu'est-ce qui réveillerait PostScript, et qu'est-ce que le réveil changerait ?

## Ce qu'il exige

- L'exécution — « interpreted by printer and RIP engines » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « untyped objects on operand stacks » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « PostScript interpreters in printers and Ghostscript » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « stack-based » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « concatenative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « page-description (Forth-flavored) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « untyped objects on operand stacks » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit PostScript, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted by printer and RIP engines » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Forth's stack discipline, the Evans & Sutherland design heritage : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — PDF (its document-model descendant), Portable Document culture, fonts (Type 1) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « stack family (Forth branch); page-description line » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « printing » : quels problèmes y résout PostScript, et qu'y perd-il ?
- Le domaine « prepress » : quels problèmes y résout PostScript, et qu'y perd-il ?
- Le domaine « early desktop publishing's engine room » : quels problèmes y résout PostScript, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la pile

- La pile dans PostScript : que devient le programme quand tout est pile — et que gagne-t-on à cette discipline ?
- Qu'est-ce que la notation polonaise inversée change à la lecture — et à qui la lecture doit-elle servir ?

## Ce qui reste à préciser

- Le statut « dormant » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — stack family (Forth branch); page-description line, Forth's stack discipline, the Evans & Sutherland design heritage, PDF (its document-model descendant) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

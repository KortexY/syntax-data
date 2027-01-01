---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — PL/I

Le sujet : PL/I — *the kitchen-sink language of the mainframe age*. Le corpus le dit en ces termes : « IBM's bold attempt to merge FORTRAN, COBOL and ALGOL into one language for everyone. »

Cette notion naît du corpus it-langs — la fiche `pl-i`
(`.draft/it-langs/pl-i.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « PL/I » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the kitchen-sink language of the mainframe age ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1964 (1960s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — IBM design committee (led by George Radin) ? Que doit-il à ses auteurs et à leur milieu (IBM (USA)) ?
- Que sait-on de PL/I sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient PL/I, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- L'exécution — « compiled » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static with famously permissive implicit conversions » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « IBM mainframe machine code » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « procedural » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « block-structured » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « object-oriented extensions later » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static with famously permissive implicit conversions » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit PL/I, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — FORTRAN (scientific), COBOL (business), ALGOL 60 (structure) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — less than IBM hoped — a lasting cautionary tale about kitchen-sink design : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Algol-family convergence of the scientific and business lines » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « IBM mainframe mixed commercial/scientific workloads » : quels problèmes y résout PL/I, et qu'y perd-il ?
- Le domaine « legacy systems » : quels problèmes y résout PL/I, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans PL/I : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans PL/I : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle procédural

- La procédure dans PL/I : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

## Ce qui reste à préciser

- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Algol-family convergence of the scientific and business lines, FORTRAN (scientific), COBOL (business), ALGOL 60 (structure) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

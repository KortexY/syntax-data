---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — C

Le sujet : C — *the lingua franca of systems programming since 1972*. Le corpus le dit en ces termes : « The portability layer of the computing world. »

Cette notion naît du corpus it-langs — la fiche `c`
(`.draft/it-langs/c.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « C » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the lingua franca of systems programming since 1972 ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1972 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Dennis Ritchie (Bell Labs) ? Que doit-il à ses auteurs et à leur milieu (Bell Labs (USA)) ?
- Que sait-on de C sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que C cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « gcc / clang toolchains; MSVC on Windows » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://en.cppreference.com/w/c : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to native machine code » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, weak (permissive conversions; undefined behavior at the edges) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « native code; libc as universal substrate; the ABI that every other language binds to » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « procedural » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « structured » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « systems » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, weak (permissive conversions; undefined behavior at the edges) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit C, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native machine code » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — B and BCPL, ALGOL 68 (declaration and operator ideas) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — C++, Objective-C, and the whole C-syntax family: Java, C# : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « BCPL-B-C lineage (Algol family branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « operating systems (Unix, Linux, Windows kernels) » : quels problèmes y résout C, et qu'y perd-il ?
- Le domaine « embedded » : quels problèmes y résout C, et qu'y perd-il ?
- Le domaine « databases » : quels problèmes y résout C, et qu'y perd-il ?
- Le domaine « language runtimes » : quels problèmes y résout C, et qu'y perd-il ?
- Le domaine « everything » : quels problèmes y résout C, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle impératif

- L'impératif dans C : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle procédural

- La procédure dans C : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle des données

- Les données dans C : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

#### L'angle du système

- Le système dans C : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- La datation — « 1972-1973 on the PDP-11; K&R book 1978; ANSI C 1989; current standard C23 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — BCPL-B-C lineage (Algol family branch), B and BCPL, ALGOL 68 (declaration and operator ideas), C++ — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

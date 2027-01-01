---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Carbon

Le sujet : Carbon — *the experimental C++ migration path (Google, 2022)*. Le corpus le dit en ces termes : « Google's experimental 'C++ successor': not a rewrite but a migration path — bidirectional interop with existing code as the prime directive. »

Cette notion naît du corpus it-langs — la fiche `carbon`
(`.draft/it-langs/carbon.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Carbon » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the experimental C++ migration path (Google, 2022) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2022 (2020s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Google (Chandler Carruth's team), public experimental ? Que doit-il à ses auteurs et à leur milieu (Google (USA)) ?
- Que sait-on de Carbon sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient Carbon, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://github.com/carbon-language/carbon : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « experimental compilers; C++-interop execution model » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, modern safety trajectory » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « LLVM toolchain experiments » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative systems » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « C++ interop-first ('successor language' ambitions) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, modern safety trajectory » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Carbon, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « experimental compilers; C++-interop execution model » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C++ (its inheritance target), Rust (its argument partner), Clang culture : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the C++-migration conversation it ignited : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C++ succession experiments (with Rust as the radical rival) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « hypothetical gradual migration of giant C++ estates » : quels problèmes y résout Carbon, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle impératif

- L'impératif dans Carbon : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de la sûreté

- La sûreté dans Carbon : contre quoi le langage protège-t-il — et à quelles libertés ?
- Qu'est-ce qu'un programme sûr — et qui en répond : le langage, l'outil, le programmeur ?

#### L'angle du système

- Le système dans Carbon : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — C++ succession experiments (with Rust as the radical rival), C++ (its inheritance target), Rust (its argument partner), Clang culture — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — TLA+

Le sujet : TLA+ — *Leslie Lamport's language for specifying before building (1999)*. Le corpus le dit en ces termes : « Lamport's language for writing down what a concurrent system must do before coding it — then machine-exploring every interleaving for deadlocks. »

Cette notion naît du corpus it-langs — la fiche `tla-plus`
(`.draft/it-langs/tla-plus.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « TLA+ » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Leslie Lamport's language for specifying before building (1999) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- La fiche dit le langage non exécutable : notation, format ou modèle — qui donc l'interprète, et où vit sa sémantique ?
- Qu'est-ce qu'un langage qui ne calcule pas — et à quel régime se reconnaît-il : décrire, contraindre, échanger, présenter ?
- Né en 1999 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Leslie Lamport (Microsoft Research) ? Que doit-il à ses auteurs et à leur milieu (Microsoft Research (USA)) ?
- Que sait-on de TLA+ sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que TLA+ cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://lamport.azurewebsites.net/tla/tla.html : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « model-checked (exhaustive finite exploration) or proved with SMT backends » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « untyped-but-checked (TLC) or typed (Apalache's SMT encoding) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « TLC model checker / Apalache; no executable output — it specifies » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « specification language for concurrent systems (temporal logic of actions) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « untyped-but-checked (TLC) or typed (Apalache's SMT encoding) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit TLA+, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « model-checked (exhaustive finite exploration) or proved with SMT backends » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — temporal logic, Lamport's distributed-systems work : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — AWS's protocol designs (famously), Azure, database concurrency specs : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « formal-specification family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « specifying and checking distributed algorithms before building them » : quels problèmes y résout TLA+, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans TLA+ : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle du système

- Le système dans TLA+ : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- La datation — « Lamport's TLA published 1994; the PlusCal language and TLC model checker ~1999-2000 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — formal-specification family, temporal logic, Lamport's distributed-systems work, AWS's protocol designs (famously) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

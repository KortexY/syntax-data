---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Prolog

Le sujet : Prolog — *programming in logic — the declarative counter-tradition (Marseille, 1972)*. Le corpus le dit en ces termes : « The logic-programming bet: state facts and rules, and let unification plus backtracking derive answers. »

Cette notion naît du corpus it-langs — la fiche `prolog`
(`.draft/it-langs/prolog.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Prolog » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « programming in logic — the declarative counter-tradition (Marseille, 1972) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1972 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Alain Colmerauer and Philippe Roussel (Universite d'Aix-Marseille), with Robert Kowalski's logic-programming theory (Edinburgh) ? Que doit-il à ses auteurs et à leur milieu (Marseille (France) and Edinburgh (UK)) ?
- Que sait-on de Prolog sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Prolog cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « swipl (SWI-Prolog), gprolus; try online at swish.swi-prolog.org » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.swi-prolog.org/pldoc/doc_for?object=manual : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted or compiled to WAM-style abstract machines » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic (untyped terms) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « SWI-Prolog, GNU Prolog, SICStus engines » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « logic programming (declarative facts and rules, unification, backtracking search) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic (untyped terms) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Prolog, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted or compiled to WAM-style abstract machines » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — automated theorem proving, Robinson's resolution : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Datalog, Mercury, Clojure's core.logic, miniKanren : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « logic family (Prolog, Datalog as query-restricted child) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « symbolic AI » : quels problèmes y résout Prolog, et qu'y perd-il ?
- Le domaine « expert systems » : quels problèmes y résout Prolog, et qu'y perd-il ?
- Le domaine « parsing » : quels problèmes y résout Prolog, et qu'y perd-il ?
- Le domaine « constraint solving » : quels problèmes y résout Prolog, et qu'y perd-il ?
- Le domaine « computational linguistics » : quels problèmes y résout Prolog, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle logique

- La logique dans Prolog : faits, règles, requêtes — qu'est-ce qu'un programme, et qu'est-ce qu'une question ?
- Que garantit la terminaison, et qu'est-ce que la garantie coûte ?

#### L'angle déclaratif

- Le déclaratif dans Prolog : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la requête

- La requête dans Prolog : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle de l'IA

- L'ère de l'IA dans Prolog : que devient un langage quand le modèle devient l'interlocuteur ?
- Qu'est-ce que l'IA change à la syntaxe — et qu'est-ce qu'elle ne changera pas ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — logic family (Prolog, Datalog as query-restricted child), automated theorem proving, Robinson's resolution, Datalog — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Cypher

Le sujet : Cypher — *queries that look like the graph they seek (2010)*. Le corpus le dit en ces termes : « The query language that draws: relationships are arrow patterns you can sketch on a napkin. »

Cette notion naît du corpus it-langs — la fiche `cypher`
(`.draft/it-langs/cypher.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Cypher » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « queries that look like the graph they seek (2010) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2010 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Neo4j engineering (Andrés Taylor led the early design) ? Que doit-il à ses auteurs et à leur milieu (Neo4j (Sweden)) ?
- Que sait-on de Cypher sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Cypher cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://neo4j.com/docs/cypher-manual/current/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « evaluated by graph engines' planners » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, property-graph typed » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Neo4j and other property-graph engines » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative graph query (ASCII-art patterns: (a)-[:KNOWS]->(b)) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic, property-graph typed » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Cypher, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by graph engines' planners » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — SQL's declarative spirit, ASCII-art diagram conventions : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — openCypher adopters, GQL ISO standard (2024) carries its DNA : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « graph query family (SPARQL's rival for property graphs) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « fraud detection » : quels problèmes y résout Cypher, et qu'y perd-il ?
- Le domaine « recommendations » : quels problèmes y résout Cypher, et qu'y perd-il ?
- Le domaine « knowledge graphs » : quels problèmes y résout Cypher, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans Cypher : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la requête

- La requête dans Cypher : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle des données

- Les données dans Cypher : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « introduced incrementally with Neo4j; openCypher specification from 2015 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — graph query family (SPARQL's rival for property graphs), SQL's declarative spirit, ASCII-art diagram conventions, openCypher adopters — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

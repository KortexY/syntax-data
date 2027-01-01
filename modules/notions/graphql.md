---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — GraphQL

Le sujet : GraphQL — *queries shaped like the data you want (2015)*. Le corpus le dit en ces termes : « Facebook's answer to mobile under-fetching: clients ask for exactly the shape they need, servers expose one typed graph instead of dozens of endpoints. »

Cette notion naît du corpus it-langs — la fiche `graphql`
(`.draft/it-langs/graphql.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « GraphQL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « queries shaped like the data you want (2015) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2015 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Lee Byron, Nick Schrock and Facebook's product infrastructure group ? Que doit-il à ses auteurs et à leur milieu (Facebook/Meta (USA)) ?
- Que sait-on de GraphQL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que GraphQL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://graphql.org/learn/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « parsed and resolved by GraphQL servers — resolvers form the execution model » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static via the schema's type system » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « GraphQL servers in every backend language; SDL schemas as contracts » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative query language over a typed schema (fields, arguments, fragments) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « executable specifications » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static via the schema's type system » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit GraphQL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « parsed and resolved by GraphQL servers — resolvers form the execution model » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Facebook's internal queries, JSON shape, SQL's declarative spirit : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the modern API stack: clients (Apollo), gateways, schema-first design culture : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « API query family (REST's structured challenger) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « mobile/web API aggregation layers » : quels problèmes y résout GraphQL, et qu'y perd-il ?
- Le domaine « CMS front-ends » : quels problèmes y résout GraphQL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans GraphQL : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la requête

- La requête dans GraphQL : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle du web

- Le web dans GraphQL : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — API query family (REST's structured challenger), Facebook's internal queries, JSON shape, SQL's declarative spirit — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — SPARQL

Le sujet : SPARQL — *querying knowledge graphs in triple patterns (2008)*. Le corpus le dit en ces termes : « The query language of the semantic web: pattern-match triples across graphs, locally or federated. »

Cette notion naît du corpus it-langs — la fiche `sparql`
(`.draft/it-langs/sparql.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « SPARQL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « querying knowledge graphs in triple patterns (2008) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2008 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — W3C RDF Data Access Working Group ? Que doit-il à ses auteurs et à leur milieu (W3C) ?
- Que sait-on de SPARQL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que SPARQL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.w3.org/TR/sparql11-query/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « evaluated by SPARQL engines over RDF stores » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, RDF-typed » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « RDF triplestores and SPARQL processors » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative graph query (triple patterns, optional joins, federated queries) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic, RDF-typed » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit SPARQL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by SPARQL engines over RDF stores » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — SQL, RDF's triple model, Datalog-ish recursion in property paths : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — knowledge graphs (Wikidata's query service is the flagship), linked data infra : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « semantic-web family (SQL's graph cousin) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « knowledge graphs » : quels problèmes y résout SPARQL, et qu'y perd-il ?
- Le domaine « library science » : quels problèmes y résout SPARQL, et qu'y perd-il ?
- Le domaine « bioinformatics ontologies » : quels problèmes y résout SPARQL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans SPARQL : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la requête

- La requête dans SPARQL : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle du web

- Le web dans SPARQL : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « W3C recommendation January 2008; SPARQL 1.1 in 2013 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — semantic-web family (SQL's graph cousin), SQL, RDF's triple model, Datalog-ish recursion in property paths — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

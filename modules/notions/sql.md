---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — SQL

Le sujet : SQL — *the declarative query language that runs the world's data*. Le corpus le dit en ces termes : « The most economically important declarative language ever: describe the result you want, and the planner finds a way. »

Cette notion naît du corpus it-langs — la fiche `sql`
(`.draft/it-langs/sql.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « SQL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the declarative query language that runs the world's data ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1974 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Donald Chamberlin and Raymond Boyce (IBM San Jose) — from their SQUARE notation ? Que doit-il à ses auteurs et à leur milieu (IBM Research, San Jose (USA)) ?
- Que sait-on de SQL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que SQL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « SQLite (zero setup), PostgreSQL, DuckDB for analytics » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.postgresql.org/docs/current/sql.html : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « declarative — engines compile queries into optimized execution plans » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, schema-driven » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « query engines of RDBMSs (Oracle, PostgreSQL, SQL Server, SQLite, MySQL), data warehouses, engines like DuckDB » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « relational » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « set-oriented » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, schema-driven » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit SQL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « declarative — engines compile queries into optimized execution plans » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Codd's relational model (1970), SQUARE : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — PL/SQL, T-SQL, PL/pgSQL (procedural wrappers), SPARQL (query idioms) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « relational query family (single root) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « data management everywhere: OLTP » : quels problèmes y résout SQL, et qu'y perd-il ?
- Le domaine « analytics » : quels problèmes y résout SQL, et qu'y perd-il ?
- Le domaine « BI » : quels problèmes y résout SQL, et qu'y perd-il ?
- Le domaine « reporting » : quels problèmes y résout SQL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans SQL : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la requête

- La requête dans SQL : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle des données

- Les données dans SQL : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « SEQUEL paper 1974; IBM System R prototype 1974-77; ANSI/ISO standard since 1986 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — relational query family (single root), Codd's relational model (1970), SQUARE, PL/SQL — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

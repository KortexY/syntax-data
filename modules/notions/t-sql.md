---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Transact-SQL (T-SQL)

Le sujet : Transact-SQL (T-SQL) — *the SQL Server dialect where business logic hides*. Le corpus le dit en ces termes : « SQL Server's native tongue: declarative queries plus procedural stored-procedure machinery, all executed next to the data. »

Cette notion naît du corpus it-langs — la fiche `t-sql`
(`.draft/it-langs/t-sql.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Transact-SQL (T-SQL) » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the SQL Server dialect where business logic hides ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1989 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Sybase (and later Microsoft) ? Que doit-il à ses auteurs et à leur milieu (Sybase / Microsoft (USA)) ?
- Que sait-on de Transact-SQL (T-SQL) sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Transact-SQL (T-SQL) cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « compiled and executed inside the database engine » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, schema-driven » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Microsoft SQL Server engine (in-database execution) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative SQL with procedural extensions (variables, control flow, triggers) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, schema-driven » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Transact-SQL (T-SQL), et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled and executed inside the database engine » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — SQL (the base), Sybase's procedural needs : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the Microsoft data platform's stored-procedure culture : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « SQL procedural-dialect family (with PL/SQL, PL/pgSQL) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « stored procedures » : quels problèmes y résout Transact-SQL (T-SQL), et qu'y perd-il ?
- Le domaine « triggers » : quels problèmes y résout Transact-SQL (T-SQL), et qu'y perd-il ?
- Le domaine « ETL inside SQL Server environments » : quels problèmes y résout Transact-SQL (T-SQL), et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans Transact-SQL (T-SQL) : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle procédural

- La procédure dans Transact-SQL (T-SQL) : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle de la requête

- La requête dans Transact-SQL (T-SQL) : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle des données

- Les données dans Transact-SQL (T-SQL) : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « Sybase SQL Server era; central to Microsoft SQL Server since its Sybase fork » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — SQL procedural-dialect family (with PL/SQL, PL/pgSQL), SQL (the base), Sybase's procedural needs, the Microsoft data platform's stored-procedure culture — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

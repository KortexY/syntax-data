---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — PL/SQL

Le sujet : PL/SQL — *Oracle's in-database procedural SQL*. Le corpus le dit en ces termes : « Oracle's procedural SQL: business logic compiled and executed next to the data. »

Cette notion naît du corpus it-langs — la fiche `pl-sql`
(`.draft/it-langs/pl-sql.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « PL/SQL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Oracle's in-database procedural SQL ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1991 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Oracle Corporation ? Que doit-il à ses auteurs et à leur milieu (Oracle (USA)) ?
- Que sait-on de PL/SQL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que PL/SQL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « compiled and executed inside the Oracle database engine » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, schema-driven » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Oracle RDBMS engine (in-database execution) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « procedural SQL (block-structured extension of SQL) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, schema-driven » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit PL/SQL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled and executed inside the Oracle database engine » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — SQL, Ada's block structure : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — enterprise database procedure culture, the pattern copied by PL/pgSQL : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « SQL procedural-dialect family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « stored procedures » : quels problèmes y résout PL/SQL, et qu'y perd-il ?
- Le domaine « triggers » : quels problèmes y résout PL/SQL, et qu'y perd-il ?
- Le domaine « batch processing in Oracle estates » : quels problèmes y résout PL/SQL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle procédural

- La procédure dans PL/SQL : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle de la requête

- La requête dans PL/SQL : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle des données

- Les données dans PL/SQL : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — SQL procedural-dialect family, SQL, Ada's block structure, enterprise database procedure culture — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

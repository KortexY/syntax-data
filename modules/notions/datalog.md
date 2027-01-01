---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Datalog

Le sujet : Datalog — *logic queries that always terminate — the quiet renaissance*. Le corpus le dit en ces termes : « Prolog with training wheels: a syntactic subset that always terminates, which makes it safe to embed everywhere. »

Cette notion naît du corpus it-langs — la fiche `datalog`
(`.draft/it-langs/datalog.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Datalog » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « logic queries that always terminate — the quiet renaissance ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1977 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — the deductive-database research community ? Que doit-il à ses auteurs et à leur milieu (academic (US and Europe)) ?
- Que sait-on de Datalog sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Datalog cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'exécution — « evaluated by Datalog engines (semi-naive bottom-up or top-down) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic terms » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « specialized engines, often compiled to C++ or running inside databases » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « logic programming restricted to queries (no function symbols, guaranteed termination) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic terms » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Datalog, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by Datalog engines (semi-naive bottom-up or top-down) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Prolog, relational algebra : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Datomic, Souffle, CodeQL/SEMMLE, Flix : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Prolog's query-restricted child » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « program analysis » : quels problèmes y résout Datalog, et qu'y perd-il ?
- Le domaine « rules engines » : quels problèmes y résout Datalog, et qu'y perd-il ?
- Le domaine « knowledge graphs » : quels problèmes y résout Datalog, et qu'y perd-il ?
- Le domaine « access policies » : quels problèmes y résout Datalog, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle logique

- La logique dans Datalog : faits, règles, requêtes — qu'est-ce qu'un programme, et qu'est-ce qu'une question ?
- Que garantit la terminaison, et qu'est-ce que la garantie coûte ?

#### L'angle de la requête

- La requête dans Datalog : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle des données

- Les données dans Datalog : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « emerged from logic-programming database research in the late 1970s; renaissance since ~2010 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Prolog's query-restricted child, Prolog, relational algebra, Datomic — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

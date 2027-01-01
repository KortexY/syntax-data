---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — XQuery

Le sujet : XQuery — *SQL-shaped functional queries over XML trees*. Le corpus le dit en ces termes : « SQL for XML trees: FLWOR expressions querying nested documents functionally. »

Cette notion naît du corpus it-langs — la fiche `xquery`
(`.draft/it-langs/xquery.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « XQuery » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « SQL-shaped functional queries over XML trees ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2004 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — W3C XML Query working group ? Que doit-il à ses auteurs et à leur milieu (W3C) ?
- Que sait-on de XQuery sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient XQuery, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « evaluated by XQuery engines over XML databases and documents » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static-ish (sequence typing) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « XQuery processors; MarkLogic/eXist databases » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « functional (FLWOR expressions: for-let-where-order-return) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static-ish (sequence typing) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit XQuery, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by XQuery engines over XML databases and documents » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — XPath, SQL's declarative spirit, Quilt proposal : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — XML database engines (eXist, MarkLogic — which powers large publishing stacks) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « XML query family (XPath's big sibling) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « publishing pipelines » : quels problèmes y résout XQuery, et qu'y perd-il ?
- Le domaine « digital libraries » : quels problèmes y résout XQuery, et qu'y perd-il ?
- Le domaine « financial data processing » : quels problèmes y résout XQuery, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans XQuery : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans XQuery, et pourquoi le langage le garde-t-il ?

#### L'angle déclaratif

- Le déclaratif dans XQuery : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la requête

- La requête dans XQuery : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle du balisage

- Le balisage dans XQuery : que structure-t-il, et qui le transforme — navigateur, générateur, œil humain ?
- Quelle sémantique le balisage porte-t-il, et laquelle lui manque ?

#### L'angle des données

- Les données dans XQuery : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « W3C working drafts from 2001; XQuery 1.0 recommendation January 2007 » : quelle année faire foi, et pour quel événement ?
- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — XML query family (XPath's big sibling), XPath, SQL's declarative spirit, Quilt proposal — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

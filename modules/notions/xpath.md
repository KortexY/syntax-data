---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — XPath

Le sujet : XPath — *the address language of XML trees*. Le corpus le dit en ces termes : « The little address language for trees: slash-separated path steps with predicates, borrowed from filesystem intuition. »

Cette notion naît du corpus it-langs — la fiche `xpath`
(`.draft/it-langs/xpath.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « XPath » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the address language of XML trees ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1999 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — W3C ? Que doit-il à ses auteurs et à leur milieu (W3C) ?
- Que sait-on de XPath sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que XPath cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « evaluated by XPath engines inside XSLT, databases and libraries » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, node/sequence typed » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « XML/JSON tree engines » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative path expressions over XML/JSON trees » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic, node/sequence typed » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit XPath, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by XPath engines inside XSLT, databases and libraries » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — filesystem path intuition applied to trees : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — every XML library's query API, XSLT, XQuery, browsers' document.evaluate : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « XML query family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « selecting nodes in documents » : quels problèmes y résout XPath, et qu'y perd-il ?
- Le domaine « config queries » : quels problèmes y résout XPath, et qu'y perd-il ?
- Le domaine « scraping » : quels problèmes y résout XPath, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans XPath : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la requête

- La requête dans XPath : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

#### L'angle de la sérialisation

- La sérialisation dans XPath : que préserve-t-elle d'une valeur, et qu'est-ce qui se perd en chemin ?
- Qu'est-ce qu'un format lisible — et à qui la lisibilité sert-elle ?

#### L'angle de la configuration

- La configuration dans XPath : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

#### L'angle du balisage

- Le balisage dans XPath : que structure-t-il, et qui le transforme — navigateur, générateur, œil humain ?
- Quelle sémantique le balisage porte-t-il, et laquelle lui manque ?

#### L'angle des données

- Les données dans XPath : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « XPath 1.0 (1999); XPath 3.1 (2017) » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — XML query family, filesystem path intuition applied to trees, every XML library's query API, XSLT — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

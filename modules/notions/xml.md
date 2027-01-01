---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — XML

Le sujet : XML — *the angle-bracket envelope of enterprise data (1998)*. Le corpus le dit en ces termes : « The universal angle-bracket envelope: SGML boiled down for the web age. »

Cette notion naît du corpus it-langs — la fiche `xml`
(`.draft/it-langs/xml.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « XML » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the angle-bracket envelope of enterprise data (1998) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- La fiche dit le langage non exécutable : notation, format ou modèle — qui donc l'interprète, et où vit sa sémantique ?
- Qu'est-ce qu'un langage qui ne calcule pas — et à quel régime se reconnaît-il : décrire, contraindre, échanger, présenter ?
- Né en 1998 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — W3C working group (Tim Bray, Jean Paoli, C. M. Sperberg-McQueen, Eve Maler, ...) ? Que doit-il à ses auteurs et à leur milieu (W3C) ?
- Que sait-on de XML sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que XML cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.w3.org/XML/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « none — parsed into trees by every XML processor (XSLT/XPath then transform it) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « validated by DTD, XSD or Relax NG schemas » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « every platform's XML parser; the angle-bracket plumbing of enterprise software » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative markup (element trees, attributes, namespaces) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « validated by DTD, XSD or Relax NG schemas » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit XML, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « none — parsed into trees by every XML processor (XSLT/XPath then transform it) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — SGML (its strict parent), HTML's success : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — SOAP, SVG, DOCX/XLSX, RSS : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « SGML family (simplified subset) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « data interchange (2000s) » : quels problèmes y résout XML, et qu'y perd-il ?
- Le domaine « document formats » : quels problèmes y résout XML, et qu'y perd-il ?
- Le domaine « configuration » : quels problèmes y résout XML, et qu'y perd-il ?
- Le domaine « messaging envelopes » : quels problèmes y résout XML, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans XML : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la configuration

- La configuration dans XML : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

#### L'angle du balisage

- Le balisage dans XML : que structure-t-il, et qui le transforme — navigateur, générateur, œil humain ?
- Quelle sémantique le balisage porte-t-il, et laquelle lui manque ?

#### L'angle du web

- Le web dans XML : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

#### L'angle des données

- Les données dans XML : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « W3C recommendation February 1998; XML 1.0 Fifth Edition 2008 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — SGML family (simplified subset), SGML (its strict parent), HTML's success, SOAP — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

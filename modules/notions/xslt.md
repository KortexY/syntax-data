---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — XSLT

Le sujet : XSLT — *functional programming smuggled in as stylesheets*. Le corpus le dit en ces termes : « The XML transformation language that made functional programming mainstream without anyone noticing: stylesheets are recursive template rules over trees. »

Cette notion naît du corpus it-langs — la fiche `xslt`
(`.draft/it-langs/xslt.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « XSLT » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « functional programming smuggled in as stylesheets ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1999 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — W3C XSL working group (James Clark shepherded 1.0) ? Que doit-il à ses auteurs et à leur milieu (W3C) ?
- Que sait-on de XSLT sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que XSLT cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « executed by XSLT processors (libxslt, Saxon) transforming XML trees » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, node-typed » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Saxon (JVM), libxslt (C) processors » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « functional (template rules, recursion — no mutable variables in 1.0) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, node-typed » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit XSLT, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « executed by XSLT processors (libxslt, Saxon) transforming XML trees » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — DSSSL (the SGML stylesheet language), functional pattern-matching : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — publishing pipelines (DOCX/EPUB generation), early web service response shaping : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « XML transformation family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « document generation pipelines » : quels problèmes y résout XSLT, et qu'y perd-il ?
- Le domaine « publishing » : quels problèmes y résout XSLT, et qu'y perd-il ?
- Le domaine « XML-era middleware » : quels problèmes y résout XSLT, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans XSLT : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans XSLT, et pourquoi le langage le garde-t-il ?

#### L'angle déclaratif

- Le déclaratif dans XSLT : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle du générique

- Le générique dans XSLT : que paramètre-t-on — des types, des valeurs, des formes ?
- Que gagne-t-on à abstraire — et qu'est-ce que l'abstraction coûte à la lecture ?

#### L'angle du balisage

- Le balisage dans XSLT : que structure-t-il, et qui le transforme — navigateur, générateur, œil humain ?
- Quelle sémantique le balisage porte-t-il, et laquelle lui manque ?

## Ce qui reste à préciser

- La datation — « XSLT 1.0 (1999); XSLT 3.0 (2017) » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — XML transformation family, DSSSL (the SGML stylesheet language), functional pattern-matching, publishing pipelines (DOCX/EPUB generation) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — CSS

Le sujet : CSS — *declarative styling — the skin of the web (1996)*. Le corpus le dit en ces termes : « The language of the web's appearance: declarative rules cascade and inherit so a thousand pages share one skin. »

Cette notion naît du corpus it-langs — la fiche `css`
(`.draft/it-langs/css.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « CSS » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « declarative styling — the skin of the web (1996) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- La fiche dit le langage non exécutable : notation, format ou modèle — qui donc l'interprète, et où vit sa sémantique ?
- Qu'est-ce qu'un langage qui ne calcule pas — et à quel régime se reconnaît-il : décrire, contraindre, échanger, présenter ?
- Né en 1996 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Hakon Wium Lie with Bert Bos (W3C) ? Que doit-il à ses auteurs et à leur milieu (CERN/W3C (Lie was Berners-Lee's colleague)) ?
- Que sait-on de CSS sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que CSS cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://developer.mozilla.org/docs/Web/CSS : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « none — applied by browser engines (layout and paint) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « n/a (property/value pairs, validated by property specs) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « browser engines' style resolution and layout machinery » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative styling: selectors » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « cascade » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « inheritance » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « custom properties » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « n/a (property/value pairs, validated by property specs) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit CSS, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « none — applied by browser engines (layout and paint) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — DSSSL-lite ideas, desktop publishing stylesheets : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Sass/SCSS, Less (its preprocessors), the entire discipline of web design : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « styling family (Sass and Less compile to it) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « presentation of every web page » : quels problèmes y résout CSS, et qu'y perd-il ?
- Le domaine « print styles » : quels problèmes y résout CSS, et qu'y perd-il ?
- Le domaine « UI theming » : quels problèmes y résout CSS, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans CSS : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle déclaratif

- Le déclaratif dans CSS : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle du web

- Le web dans CSS : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « Lie's proposal 1994; CSS1 December 1996; CSS3 modular era » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — styling family (Sass and Less compile to it), DSSSL-lite ideas, desktop publishing stylesheets, Sass/SCSS — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

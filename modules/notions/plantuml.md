---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — PlantUML

Le sujet : PlantUML — *diagrams as text — UML in version control*. Le corpus le dit en ces termes : « UML you can type and diff: one line per arrow, diagrams that live in git next to the code they describe. »

Cette notion naît du corpus it-langs — la fiche `plantuml`
(`.draft/it-langs/plantuml.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « PlantUML » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « diagrams as text — UML in version control ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- La fiche dit le langage non exécutable : notation, format ou modèle — qui donc l'interprète, et où vit sa sémantique ?
- Qu'est-ce qu'un langage qui ne calcule pas — et à quel régime se reconnaît-il : décrire, contraindre, échanger, présenter ?
- Né en 2009 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Arnaud Roques and contributors ? Que doit-il à ses auteurs et à leur milieu (open source (France)) ?
- Que sait-on de PlantUML sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que PlantUML cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « rendered by the PlantUML engine (Graphviz/Elastic lay out) into images » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « n/a (line-oriented keywords) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « PlantUML's Java renderer (Graphviz underneath) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative diagram DSL (UML and beyond: sequence, class, Gantt, mind maps) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « n/a (line-oriented keywords) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit PlantUML, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « rendered by the PlantUML engine (Graphviz/Elastic lay out) into images » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — UML's vocabulary, dot's graph description ideas : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — docs-as-code toolchains, IDE plugins, Confluence integrations : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « diagram-as-code family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « software architecture diagrams kept in version control » : quels problèmes y résout PlantUML, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans PlantUML : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la modélisation

- La modélisation dans PlantUML : que capture-t-elle du réel, et que laisse-t-elle dehors ?
- Le modèle précède-t-il le programme — ou n'est-il qu'une vue parmi les autres ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — diagram-as-code family, UML's vocabulary, dot's graph description ideas, docs-as-code toolchains — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Pkl

Le sujet : Pkl — *typed configuration from Apple (2024)*. Le corpus le dit en ces termes : « Apple's open-source configuration language: schemas as classes, validation before deployment, generated output for the formats you already run. »

Cette notion naît du corpus it-langs — la fiche `pkl`
(`.draft/it-langs/pkl.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Pkl » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « typed configuration from Apple (2024) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- La fiche dit le langage non exécutable : notation, format ou modèle — qui donc l'interprète, et où vit sa sémantique ?
- Qu'est-ce qu'un langage qui ne calcule pas — et à quel régime se reconnaît-il : décrire, contraindre, échanger, présenter ?
- Né en 2024 (2020s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Apple ? Que doit-il à ses auteurs et à leur milieu (Apple (USA)) ?
- Que sait-on de Pkl sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Pkl cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://pkl-lang.org/main/current/index.html : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « evaluated by Pkl tooling; outputs JSON/YAML/properties for other systems » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static-ish schema layer over dynamic values » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Pkl evaluators (JVM/CLI) emitting standard config formats » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative configuration with a real constraint language (classes, validation) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static-ish schema layer over dynamic values » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Pkl, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by Pkl tooling; outputs JSON/YAML/properties for other systems » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — the YAML/JSON chaos it polices, configuration-checking needs at Apple scale : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — config generation pipelines across its tooling : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « configuration family (the typed branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « typed » : quels problèmes y résout Pkl, et qu'y perd-il ?
- Le domaine « validated configuration for large estates » : quels problèmes y résout Pkl, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans Pkl : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la sérialisation

- La sérialisation dans Pkl : que préserve-t-elle d'une valeur, et qu'est-ce qui se perd en chemin ?
- Qu'est-ce qu'un format lisible — et à qui la lisibilité sert-elle ?

#### L'angle de la configuration

- La configuration dans Pkl : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — configuration family (the typed branch), the YAML/JSON chaos it polices, configuration-checking needs at Apple scale, config generation pipelines across its tooling — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

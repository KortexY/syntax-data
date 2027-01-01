---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Dockerfile

Le sujet : Dockerfile — *the recipe language of containers (2013)*. Le corpus le dit en ces termes : « The recipe language of the container age: each instruction bakes a filesystem layer, and the cache decides your build time. »

Cette notion naît du corpus it-langs — la fiche `dockerfile`
(`.draft/it-langs/dockerfile.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Dockerfile » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the recipe language of containers (2013) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2013 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Docker (dotCloud team, Solomon Hykes) ? Que doit-il à ses auteurs et à leur milieu (dotCloud/Docker (France/USA)) ?
- Que sait-on de Dockerfile sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Dockerfile cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « executed by container builders into image layers » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « n/a (instruction streams) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Docker/BuildKit/Podman builders producing layer filesystems » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative build recipe (layer-producing instructions: FROM, RUN, COPY) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « n/a (instruction streams) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Dockerfile, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « executed by container builders into image layers » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Make's imperative recipes, Vagrantfile's reproducibility goals : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — OCI image spec culture, BuildKit's frontend extensions : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « container/build-recipe family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « packaging every server application on Earth » : quels problèmes y résout Dockerfile, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle impératif

- L'impératif dans Dockerfile : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de la configuration

- La configuration dans Dockerfile : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — container/build-recipe family, Make's imperative recipes, Vagrantfile's reproducibility goals, OCI image spec culture — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

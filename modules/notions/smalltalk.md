---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Smalltalk

Le sujet : Smalltalk — *everything is an object, everything is live (PARC, 1972)*. Le corpus le dit en ces termes : « The purest expression of object orientation: even control structures are messages between objects, inside a live, inspectable image. »

Cette notion naît du corpus it-langs — la fiche `smalltalk`
(`.draft/it-langs/smalltalk.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Smalltalk » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « everything is an object, everything is live (PARC, 1972) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1972 (1970s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Alan Kay, Dan Ingalls, Adele Goldberg and the Learning Research Group (Xerox PARC) ? Que doit-il à ses auteurs et à leur milieu (Xerox PARC (USA)) ?
- Que sait-on de Smalltalk sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Smalltalk cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « Pharo, Squeak/Scratch lineage; GNU Smalltalk » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://pharo.org/documentation : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « bytecode on a virtual machine with JIT research roots » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Smalltalk-80-style image-based VMs; Pharo and Squeak today » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « pure object-oriented (message passing to objects, everything is an object) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « live reflective environment » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Smalltalk, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « bytecode on a virtual machine with JIT research roots » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Simula (classes), Lisp (dynamic live systems), Kay's biology-inspired message metaphor : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Objective-C, Ruby, Java (object semantics), Python (object model partly) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Lisp-family branch by philosophy — the OOP taproot with Simula » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « education (Kay's original goal) » : quels problèmes y résout Smalltalk, et qu'y perd-il ?
- Le domaine « enterprise apps in the 90s » : quels problèmes y résout Smalltalk, et qu'y perd-il ?
- Le domaine « live research environments » : quels problèmes y résout Smalltalk, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans Smalltalk : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle de l'enseignement

- L'enseignement dans Smalltalk : qu'est-ce qu'un bon premier langage — et que dit le choix de Smalltalk sur ceux qui l'apprennent ?
- Qu'est-ce que Smalltalk enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- La datation — « Smalltalk-72 through Smalltalk-80 (1980) — the released classic » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Lisp-family branch by philosophy — the OOP taproot with Simula, Simula (classes), Lisp (dynamic live systems), Kay's biology-inspired message metaphor — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

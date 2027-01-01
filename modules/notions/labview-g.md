---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — LabVIEW G

Le sujet : LabVIEW G — *wires, not text — the dataflow language of laboratories*. Le corpus le dit en ces termes : « National Instruments' graphical language where data literally flows along wires — and parallelism is the default. »

Cette notion naît du corpus it-langs — la fiche `labview-g`
(`.draft/it-langs/labview-g.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « LabVIEW G » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « wires, not text — the dataflow language of laboratories ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1986 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Jeff Kodosky and National Instruments ? Que doit-il à ses auteurs et à leur milieu (National Instruments, Austin (USA)) ?
- Que sait-on de LabVIEW G sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que LabVIEW G cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'exécution — « compiled by the LabVIEW runtime (parallel dataflow execution) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static per wire (color-coded types) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « LabVIEW runtime with hardware drivers underneath » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « visual dataflow programming (wires carry data between nodes) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static per wire (color-coded types) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit LabVIEW G, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled by the LabVIEW runtime (parallel dataflow execution) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — instrument control workflows on Apple Macintosh : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the measurement/automation profession's whole practice : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « visual dataflow family (measurement branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « test benches » : quels problèmes y résout LabVIEW G, et qu'y perd-il ?
- Le domaine « industrial automation » : quels problèmes y résout LabVIEW G, et qu'y perd-il ?
- Le domaine « instrumentation » : quels problèmes y résout LabVIEW G, et qu'y perd-il ?
- Le domaine « lab control » : quels problèmes y résout LabVIEW G, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans LabVIEW G : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle du système

- Le système dans LabVIEW G : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — visual dataflow family (measurement branch), instrument control workflows on Apple Macintosh, the measurement/automation profession's whole practice — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

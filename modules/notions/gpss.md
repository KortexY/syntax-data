---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — GPSS

Le sujet : GPSS — *the original queuing-simulation block language*. Le corpus le dit en ces termes : « The first widely used discrete-event simulation language: models are built by chaining blocks (GENERATE, SEIZE, RELEASE...). »

Cette notion naît du corpus it-langs — la fiche `gpss`
(`.draft/it-langs/gpss.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « GPSS » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the original queuing-simulation block language ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1961 (1960s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Geoffrey Gordon (IBM) ? Que doit-il à ses auteurs et à leur milieu (IBM (USA)) ?
- Que sait-on de GPSS sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient GPSS, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- L'exécution — « interpreted simulation engine » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « n/a (entities flowing through blocks) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « simulation engines on mainframes, then PCs » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « discrete-event simulation » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « process-interaction » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « n/a (entities flowing through blocks) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit GPSS, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted simulation engine » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — operations-research queuing models : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — later simulation tools and courses (the block-flow worldview) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « simulation DSL family (commercial descendants such as GPSS/H and GPSS World) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « queueing simulation: factories » : quels problèmes y résout GPSS, et qu'y perd-il ?
- Le domaine « airports » : quels problèmes y résout GPSS, et qu'y perd-il ?
- Le domaine « call centers » : quels problèmes y résout GPSS, et qu'y perd-il ?
- Le domaine « hospitals » : quels problèmes y résout GPSS, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

## Ce qui reste à préciser

- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — simulation DSL family (commercial descendants such as GPSS/H and GPSS World), operations-research queuing models, later simulation tools and courses (the block-flow worldview) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

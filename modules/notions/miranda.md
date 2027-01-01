---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Miranda

Le sujet : Miranda — *the proprietary lazy FP language that provoked Haskell*. Le corpus le dit en ces termes : « Turner's proprietary lazy functional language, which popularized guards and list comprehensions. »

Cette notion naît du corpus it-langs — la fiche `miranda`
(`.draft/it-langs/miranda.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Miranda » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the proprietary lazy FP language that provoked Haskell ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1985 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — David Turner (Research Software Ltd) ? Que doit-il à ses auteurs et à leur milieu (UK) ?
- Que sait-on de Miranda sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « historical » : que reste-t-il à étudier d'un langage historique — et à quoi sert-il encore ?
- Que conserve-t-on de Miranda : des programmes, des idées, une leçon — et lequel des trois pèse le plus ?

## Ce qu'il exige

- L'exécution — « interpreted (with lazy graph reduction) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, inferred (polymorphic) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Turner's interpreter » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « pure » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « lazy » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « functional (guards, algebraic types, list comprehensions) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, inferred (polymorphic) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Miranda, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted (with lazy graph reduction) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Turner's own SASL and KRC, Landin's ISWIM : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Haskell (directly — the committee formed to build an open Miranda successor) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « lazy functional line: SASL/KRC → Miranda → Haskell » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « research » : quels problèmes y résout Miranda, et qu'y perd-il ?
- Le domaine « teaching lazy functional programming » : quels problèmes y résout Miranda, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Miranda : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Miranda, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans Miranda : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle de l'enseignement

- L'enseignement dans Miranda : qu'est-ce qu'un bon premier langage — et que dit le choix de Miranda sur ceux qui l'apprennent ?
- Qu'est-ce que Miranda enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- Le statut « historical » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — lazy functional line: SASL/KRC → Miranda → Haskell, Turner's own SASL and KRC, Landin's ISWIM, Haskell (directly — the committee formed to build an open Miranda successor) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Self

Le sujet : Self — *no classes, world-class JIT — JavaScript's other parent (1987)*. Le corpus le dit en ces termes : « The language that deleted classes: objects inherit from objects by delegation. »

Cette notion naît du corpus it-langs — la fiche `self`
(`.draft/it-langs/self.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Self » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « no classes, world-class JIT — JavaScript's other parent (1987) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1987 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — David Ungar and Randall Smith (Stanford, then Sun Microsystems Labs) ? Que doit-il à ses auteurs et à leur milieu (Stanford / Sun Labs (USA)) ?
- Que sait-on de Self sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « dormant » : qu'est-ce qui dort — le langage, ses outils, ses usages ?
- Qu'est-ce qui réveillerait Self, et qu'est-ce que le réveil changerait ?

## Ce qu'il exige

- L'exécution — « interpreted with pioneering JIT (polymorphic inline caches) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Self VM with morphic UI » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « prototype-based object orientation (no classes — objects clone objects) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « live environment » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Self, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted with pioneering JIT (polymorphic inline caches) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Smalltalk : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — JavaScript's prototype model (direct), the HotSpot JVM (its JIT team's next act), the debugging-in-a-live-world ideal : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Smalltalk branch — radical simplification » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « language research » : quels problèmes y résout Self, et qu'y perd-il ?
- Le domaine « JIT invention » : quels problèmes y résout Self, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans Self : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

## Ce qui reste à préciser

- Le statut « dormant » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Smalltalk branch — radical simplification, Smalltalk, JavaScript's prototype model (direct), the HotSpot JVM (its JIT team's next act) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

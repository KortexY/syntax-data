---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Scala

Le sujet : Scala — *OO and FP unified on the JVM — the language of Spark*. Le corpus le dit en ces termes : « Odersky's fusion thesis: Java's platform with ML's type discipline and functional style. »

Cette notion naît du corpus it-langs — la fiche `scala`
(`.draft/it-langs/scala.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Scala » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « OO and FP unified on the JVM — the language of Spark ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2004 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Martin Odersky (EPFL) ? Que doit-il à ses auteurs et à leur milieu (EPFL (Switzerland)) ?
- Que sait-on de Scala sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Scala cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « via Coursier/sbt; try Scala on the browser at scastie.scala-lang.org » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://docs.scala-lang.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to JVM bytecode (Scala.js and Scala Native as alternate targets) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, local type inference, implicits/givens » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the JVM; Spark data engines at planetary scale » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « hybrid: object-oriented plus functional (immutability encouraged; actors in the library ecosystem) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong, local type inference, implicits/givens » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Scala, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to JVM bytecode (Scala.js and Scala Native as alternate targets) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Java, ML family, Pizza (Odersky's earlier Java extension) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Kotlin (its pragmatic rival), Spark's API design, akka's actor culture, the FP-in-enterprise wave : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « ML-on-JVM fusion line » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « big data (Apache Spark is written in it) » : quels problèmes y résout Scala, et qu'y perd-il ?
- Le domaine « high-throughput back-ends » : quels problèmes y résout Scala, et qu'y perd-il ?
- Le domaine « FP adoption paths » : quels problèmes y résout Scala, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Scala : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle fonctionnel

- Le fonctionnel dans Scala : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Scala, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans Scala : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

## Ce qui reste à préciser

- La datation — « 3.0 (2021) rebuilt the surface syntax on the same semantics » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — ML-on-JVM fusion line, Java, ML family, Pizza (Odersky's earlier Java extension) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

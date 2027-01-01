---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Java

Le sujet : Java — *the JVM bet that won enterprise computing (1995)*. Le corpus le dit en ces termes : « The write-once-run-anywhere bet: C-shaped syntax, memory-safe objects, and a virtual machine that JIT-compiles bytecode. »

Cette notion naît du corpus it-langs — la fiche `java`
(`.draft/it-langs/java.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Java » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the JVM bet that won enterprise computing (1995) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1995 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — James Gosling and team (Sun Microsystems) ? Que doit-il à ses auteurs et à leur milieu (Sun Microsystems (USA)) ?
- Que sait-on de Java sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Java cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « a JDK (Temurin, Corretto); Maven/Gradle build » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://dev.java/learn/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to JVM bytecode; JIT-compiled at runtime » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, nominal » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the JVM: class files, JIT, garbage collection, a universe of tooling » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « class-based object-oriented » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « with growing functional features » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, nominal » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Java, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to JVM bytecode; JIT-compiled at runtime » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C/C++ (syntax), Smalltalk (object model), Mesa/Modula-3 (module ideas) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — C# (direct rival), Kotlin, Scala, Groovy — and the JVM as a language platform : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C-syntax family with Smalltalk's object semantics and a VM » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « enterprise back-ends » : quels problèmes y résout Java, et qu'y perd-il ?
- Le domaine « Android (pre-Kotlin) » : quels problèmes y résout Java, et qu'y perd-il ?
- Le domaine « big data (Hadoop, Kafka, Elasticsearch) » : quels problèmes y résout Java, et qu'y perd-il ?
- Le domaine « banking » : quels problèmes y résout Java, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Java : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Java, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans Java : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans Java : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

## Ce qui reste à préciser

- La datation — « Oak project 1991; Java 1.0 1995; current LTS cadence since 2018 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — C-syntax family with Smalltalk's object semantics and a VM, C/C++ (syntax), Smalltalk (object model), Mesa/Modula-3 (module ideas) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

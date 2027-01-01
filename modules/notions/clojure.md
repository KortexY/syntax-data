---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Clojure

Le sujet : Clojure — *the Lisp that abolished mutable state (2007)*. Le corpus le dit en ces termes : « Hickey's modern Lisp bet: parentheses kept, mutation dropped. »

Cette notion naît du corpus it-langs — la fiche `clojure`
(`.draft/it-langs/clojure.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Clojure » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the Lisp that abolished mutable state (2007) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2007 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Rich Hickey ? Que doit-il à ses auteurs et à leur milieu (independent (USA)) ?
- Que sait-on de Clojure sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Clojure cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « clojure CLI tools, or Babashka for instant scripting; try at tryclojure.org » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://clojure.org/guides/getting_started : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to JVM bytecode (ClojureScript to JS, ClojureCLR to .NET) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong, with optional type hints and specs » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the JVM with persistent-vector machinery; atom/STM for state » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional Lisp with immutable persistent data structures » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic, strong, with optional type hints and specs » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Clojure, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to JVM bytecode (ClojureScript to JS, ClojureCLR to .NET) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Lisp, ML's persistent structures research, Haskell's purity culture : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — ClojureScript, Babashka (fast native scripting), the Clojure community's library patterns : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Lisp family — the immutable-data branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « data-heavy back-ends » : quels problèmes y résout Clojure, et qu'y perd-il ?
- Le domaine « streaming pipelines » : quels problèmes y résout Clojure, et qu'y perd-il ?
- Le domaine « fintech » : quels problèmes y résout Clojure, et qu'y perd-il ?
- Le domaine « config DSLs » : quels problèmes y résout Clojure, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du tableau

- Le tableau dans Clojure : que change le fait de penser en tableaux — et où commence la difficulté ?
- Que doit savoir un programmeur pour écrire juste — et le langage le lui fait-il savoir ?

#### L'angle fonctionnel

- Le fonctionnel dans Clojure : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Clojure, et pourquoi le langage le garde-t-il ?

#### L'angle de la configuration

- La configuration dans Clojure : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Lisp family — the immutable-data branch, Lisp, ML's persistent structures research, Haskell's purity culture — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

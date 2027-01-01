---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Eiffel

Le sujet : Eiffel — *design by contract, made executable (Meyer, 1986)*. Le corpus le dit en ces termes : « Bertrand Meyer's language where every method ships with requires/ensures clauses — executable specifications. »

Cette notion naît du corpus it-langs — la fiche `eiffel`
(`.draft/it-langs/eiffel.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Eiffel » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « design by contract, made executable (Meyer, 1986) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1986 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Bertrand Meyer (Interactive Software Engineering, France) ? Que doit-il à ses auteurs et à leur milieu (France / Santa Barbara (Meyer's ISE)) ?
- Que sait-on de Eiffel sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Eiffel cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'exécution — « compiled to native code (EiffelStudio can emit C) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « EiffelStudio compiler to C/native » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « object-oriented » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « contract-driven (design by contract) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Eiffel, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native code (EiffelStudio can emit C) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Simula (classes), Ada (rigor), Z specifications (contract ideas) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Ada 2012 contracts, Racket's contracts, Clojure spec (spirit) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Simula/Ada-flavored OO research line » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « reliable OO teaching » : quels problèmes y résout Eiffel, et qu'y perd-il ?
- Le domaine « finance and transport systems where contracts pay » : quels problèmes y résout Eiffel, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans Eiffel : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle de l'enseignement

- L'enseignement dans Eiffel : qu'est-ce qu'un bon premier langage — et que dit le choix de Eiffel sur ceux qui l'apprennent ?
- Qu'est-ce que Eiffel enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Simula/Ada-flavored OO research line, Simula (classes), Ada (rigor), Z specifications (contract ideas) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

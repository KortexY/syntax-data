---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Gleam

Le sujet : Gleam — *static types on Erlang's legendary VM (1.0 in 2024)*. Le corpus le dit en ces termes : « The missing link of the BEAM world: Erlang's nine-nines runtime with a modern static type system. »

Cette notion naît du corpus it-langs — la fiche `gleam`
(`.draft/it-langs/gleam.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Gleam » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « static types on Erlang's legendary VM (1.0 in 2024) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2019 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Louis Pilfold and community ? Que doit-il à ses auteurs et à leur milieu (open source (UK)) ?
- Que sait-on de Gleam sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Gleam cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://gleam.run/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to BEAM bytecode (Erlang's VM); transpiles to JS too » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, inferred » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the BEAM VM with OTP interop » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « statically-typed functional on the BEAM » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong, inferred » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Gleam, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to BEAM bytecode (Erlang's VM); transpiles to JS too » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Erlang/Elixir (platform), Elm/Rust (type taste) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the typed-BEAM hope : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « BEAM family — the typed branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « concurrent » : quels problèmes y résout Gleam, et qu'y perd-il ?
- Le domaine « fault-tolerant web services with static types » : quels problèmes y résout Gleam, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Gleam : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Gleam, et pourquoi le langage le garde-t-il ?

#### L'angle du web

- Le web dans Gleam : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « 1.0 in March 2024 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — BEAM family — the typed branch, Erlang/Elixir (platform), Elm/Rust (type taste), the typed-BEAM hope — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

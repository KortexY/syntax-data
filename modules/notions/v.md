---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — V

Le sujet : V — *the minimalist compile-to-C challenger (2019)*. Le corpus le dit en ces termes : « The '1 MB compiler, seconds-long builds' language: Go-ish syntax compiling through C with a UI toolkit in stdlib. »

Cette notion naît du corpus it-langs — la fiche `v`
(`.draft/it-langs/v.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « V » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the minimalist compile-to-C challenger (2019) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2019 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Alexander Medvednikov and community ? Que doit-il à ses auteurs et à leur milieu (open source (community)) ?
- Que sait-on de V sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « maintained » : que signifie entretenir sans faire vivre — et à quel signal le langage s'éteindrait-il ?
- Qui maintient V, et au nom de quoi : la compatibilité, la mémoire, la dette ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://github.com/vlang/v/blob/master/doc/docs.md : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « transpiled to C (and JS/wasm) — compiles in seconds » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, minimal » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « self-hosted compiler bootstrapping to C » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « simple imperative: no null » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « no globals » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « fast compilation » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, minimal » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit V, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « transpiled to C (and JS/wasm) — compiles in seconds » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Go (surface), Oberon (taste), Zig-adjacent ambition : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the fast-compile believer crowd : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « compile-to-C family (Go-flavored) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « CLI tools » : quels problèmes y résout V, et qu'y perd-il ?
- Le domaine « web back-ends (vweb) » : quels problèmes y résout V, et qu'y perd-il ?
- Le domaine « UI experiments (a UI library in the stdlib) » : quels problèmes y résout V, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle ésotérique

- L'ésotérisme dans V : que prouve un langage qui ne sert pas — la limite, l'humour, la théorie ?
- Qu'est-ce qu'écrire un programme minimal révèle de la programmation elle-même ?

#### L'angle impératif

- L'impératif dans V : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de la sûreté

- La sûreté dans V : contre quoi le langage protège-t-il — et à quelles libertés ?
- Qu'est-ce qu'un programme sûr — et qui en répond : le langage, l'outil, le programmeur ?

#### L'angle du web

- Le web dans V : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- Le statut « maintained » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — compile-to-C family (Go-flavored), Go (surface), Oberon (taste), Zig-adjacent ambition — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

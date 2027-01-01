---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Bitcoin Script

Le sujet : Bitcoin Script — *stack predicates guarding a trillion-dollar ledger (2009)*. Le corpus le dit en ces termes : « The first widely-used 'smart contract' language: a Forth-style stack with loops removed on purpose, so validity stays decidable and consensus safe. »

Cette notion naît du corpus it-langs — la fiche `bitcoin-script`
(`.draft/it-langs/bitcoin-script.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Bitcoin Script » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « stack predicates guarding a trillion-dollar ledger (2009) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2009 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Satoshi Nakamoto (in the Bitcoin whitepaper and reference client) ? Que doit-il à ses auteurs et à leur milieu (Bitcoin (pseudonymous author)) ?
- Que sait-on de Bitcoin Script sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Bitcoin Script cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « executed by Bitcoin's consensus VM when transactions validate » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « untyped stack values (limited opcodes) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Bitcoin nodes' consensus rules » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « stack-based » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « deliberately non-Turing-complete predicate language » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « untyped stack values (limited opcodes) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Bitcoin Script, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « executed by Bitcoin's consensus VM when transactions validate » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Forth's stack model (deliberately restricted: no loops) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Ethereum's EVM culture (as the counter-example that motivated it) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « smart-contract family — the minimalist ancestor » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « locking/unlocking conditions on bitcoin transactions (multisig, timelocks) » : quels problèmes y résout Bitcoin Script, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle ésotérique

- L'ésotérisme dans Bitcoin Script : que prouve un langage qui ne sert pas — la limite, l'humour, la théorie ?
- Qu'est-ce qu'écrire un programme minimal révèle de la programmation elle-même ?

#### L'angle de la pile

- La pile dans Bitcoin Script : que devient le programme quand tout est pile — et que gagne-t-on à cette discipline ?
- Qu'est-ce que la notation polonaise inversée change à la lecture — et à qui la lecture doit-elle servir ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — smart-contract family — the minimalist ancestor, Forth's stack model (deliberately restricted: no loops), Ethereum's EVM culture (as the counter-example that motivated it) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

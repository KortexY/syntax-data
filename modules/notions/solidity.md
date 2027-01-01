---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Solidity

Le sujet : Solidity — *Ethereum's contract language — billions moved, lessons learned (2014)*. Le corpus le dit en ces termes : « The language that taught the world 'code is law' — and its price: contracts holding billions compile to EVM bytecode where a bug is forever. »

Cette notion naît du corpus it-langs — la fiche `solidity`
(`.draft/it-langs/solidity.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Solidity » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Ethereum's contract language — billions moved, lessons learned (2014) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2014 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Gavin Wood (proposal) and the Ethereum Solidity team ? Que doit-il à ses auteurs et à leur milieu (Ethereum Foundation (Switzerland/Germany)) ?
- Que sait-on de Solidity sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Solidity cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://docs.soliditylang.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to EVM bytecode; executed by every Ethereum node » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong-ish (safety is famously the programmer's burden) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Ethereum Virtual Machine; gas metering on every operation » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « contract-oriented OO » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « static » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « with the EVM's gas economics as a first-class concern » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong-ish (safety is famously the programmer's burden) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Solidity, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to EVM bytecode; executed by every Ethereum node » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — JavaScript-flavored syntax over EVM semantics : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Vyper (as the minimalist rival), the whole DeFi contract corpus : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « smart-contract family — the incumbent branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « DeFi protocols » : quels problèmes y résout Solidity, et qu'y perd-il ?
- Le domaine « NFT contracts » : quels problèmes y résout Solidity, et qu'y perd-il ?
- Le domaine « DAOs » : quels problèmes y résout Solidity, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans Solidity : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle de la sûreté

- La sûreté dans Solidity : contre quoi le langage protège-t-il — et à quelles libertés ?
- Qu'est-ce qu'un programme sûr — et qui en répond : le langage, l'outil, le programmeur ?

## Ce qui reste à préciser

- La datation — « Gavin Wood's proposal; developed by Ethereum's Christian Reitwiessner and team » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — smart-contract family — the incumbent branch, JavaScript-flavored syntax over EVM semantics, Vyper (as the minimalist rival), the whole DeFi contract corpus — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

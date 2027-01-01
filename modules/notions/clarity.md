---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Clarity

Le sujet : Clarity — *decidable, interpreted, Lisp-shaped contracts on Bitcoin*. Le corpus le dit en ces termes : « The Lisp-shaped contract language that publishes its source and refuses Turing completeness: every contract's cost is decidable by reading it. »

Cette notion naît du corpus it-langs — la fiche `clarity`
(`.draft/it-langs/clarity.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Clarity » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « decidable, interpreted, Lisp-shaped contracts on Bitcoin ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2019 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Blockstack/Stacks team (Muneeb Ali's group) ? Que doit-il à ses auteurs et à leur milieu (Blockstack PBC (USA)) ?
- Que sait-on de Clarity sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Clarity cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « interpreted on the Stacks chain — source is what's published » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Stacks blockchain anchored to Bitcoin » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « interpreted » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « decidability-first contract language (no Turing-completeness by design) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Clarity, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted on the Stacks chain — source is what's published » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Lisp (surface), Bitcoin Script's minimalism, Solidity's lessons : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the decidability camp of smart contracts : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « smart-contract family — the interpreted-decidable branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « Bitcoin-anchored smart contracts » : quels problèmes y résout Clarity, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — smart-contract family — the interpreted-decidable branch, Lisp (surface), Bitcoin Script's minimalism, Solidity's lessons — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

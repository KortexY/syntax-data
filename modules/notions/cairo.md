---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Cairo

Le sujet : Cairo — *programs that prove themselves (StarkWare, 2020)*. Le corpus le dit en ces termes : « A language whose unit of meaning is the proof: running a program produces cryptographic evidence it ran correctly. »

Cette notion naît du corpus it-langs — la fiche `cairo`
(`.draft/it-langs/cairo.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Cairo » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « programs that prove themselves (StarkWare, 2020) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2020 (2020s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — StarkWare Industries ? Que doit-il à ses auteurs et à leur milieu (StarkWare (Israel)) ?
- Que sait-on de Cairo sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Cairo cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.cairo-lang.org/docs/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to Cairo assembly; executed by provers whose outputs are verified on-chain » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static (Cairo 1.0), strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « prover/verifier pairs; proofs verified on Ethereum » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « provable computation: the language's execution generates a STARK validity proof » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static (Cairo 1.0), strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Cairo, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to Cairo assembly; executed by provers whose outputs are verified on-chain » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — STARK mathematics, Rust-like surface in 1.0 : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Starknet and the zk-rollup ecosystem : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « ZK-proving family (its own branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « ZK rollups » : quels problèmes y résout Cairo, et qu'y perd-il ?
- Le domaine « provable off-chain compute » : quels problèmes y résout Cairo, et qu'y perd-il ?
- Le domaine « on-chain games with hidden state » : quels problèmes y résout Cairo, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la preuve

- La preuve dans Cairo : que signifie qu'un programme prouve — et qui vérifie le vérificateur ?
- Que coûte la preuve, et qu'achète-t-elle ?

#### L'angle du jeu

- Le jeu dans Cairo : que doit dire un langage au temps réel — et qu'est-ce que le cadre impose ?
- Qu'est-ce que le jeu pardonne au programme — et qu'est-ce qu'il ne pardonne jamais ?

## Ce qui reste à préciser

- La datation — « StarkWare's provable-computation language; Cairo 1.0 (2023) rewrote the surface in Rust-like syntax » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — ZK-proving family (its own branch), STARK mathematics, Rust-like surface in 1.0, Starknet and the zk-rollup ecosystem — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Mojo

Le sujet : Mojo — *Chris Lattner's bet on one language for all of AI (2023)*. Le corpus le dit en ces termes : « Lattner's post-LLVM/Swift wager: one language from research notebook to GPU kernel — Python's surface over MLIR's machinery. »

Cette notion naît du corpus it-langs — la fiche `mojo`
(`.draft/it-langs/mojo.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Mojo » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Chris Lattner's bet on one language for all of AI (2023) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2023 (2020s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Modular (Chris Lattner's company) ? Que doit-il à ses auteurs et à leur milieu (Modular Inc (USA)) ?
- Que sait-on de Mojo sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Mojo cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://docs.modular.com/mojo/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled via MLIR to native (and GPU) code » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static (with 'struct') + dynamic ('fn'/'def' modes), strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « MLIR stack; claims Python-scale interop with native-speed kernels » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « systems language for AI: Python superset ambitions » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « ownership types » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « SIMD-first » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static (with 'struct') + dynamic ('fn'/'def' modes), strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Mojo, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled via MLIR to native (and GPU) code » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Python (the interop promise), Swift and Rust (ownership/SIMD taste), MLIR (Lattner's own IR) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the AI-infra systems wave it anchors : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Python's family married to Swift/LLVM lineage » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « AI kernel authorship » : quels problèmes y résout Mojo, et qu'y perd-il ?
- Le domaine « accelerator programming » : quels problèmes y résout Mojo, et qu'y perd-il ?
- Le domaine « replacing C++/CUDA glue in ML stacks » : quels problèmes y résout Mojo, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du GPU

- Le GPU dans Mojo : que signifie écrire pour mille cœurs — et qu'est-ce que le modèle de programmation efface ?
- Où passe la frontière entre le langage et l'architecture — et qui la dessine ?

#### L'angle de l'IA

- L'ère de l'IA dans Mojo : que devient un langage quand le modèle devient l'interlocuteur ?
- Qu'est-ce que l'IA change à la syntaxe — et qu'est-ce qu'elle ne changera pas ?

#### L'angle du système

- Le système dans Mojo : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — Python's family married to Swift/LLVM lineage, Python (the interop promise), Swift and Rust (ownership/SIMD taste), MLIR (Lattner's own IR) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

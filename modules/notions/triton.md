---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Triton

Le sujet : Triton — *GPU kernels written in Python-flavored blocks (2019)*. Le corpus le dit en ces termes : « The kernel language of the AI era's middle layer: Python decorators and tensor blocks, compiled to GPU machine code. »

Cette notion naît du corpus it-langs — la fiche `triton`
(`.draft/it-langs/triton.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Triton » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « GPU kernels written in Python-flavored blocks (2019) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2019 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Philippe Tillet (NYU research), then OpenAI's team ? Que doit-il à ses auteurs et à leur milieu (New York University → OpenAI (USA/France roots)) ?
- Que sait-on de Triton sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Triton cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://triton-lang.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled through MLIR to GPU code (NVIDIA primarily) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static via JIT specialization on shapes/dtypes » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « compiles to PTX/SASS via MLIR; runs inside PyTorch pipelines » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « Python-embedded DSL for GPU kernels (blocks of tensors as the programming unit) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static via JIT specialization on shapes/dtypes » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Triton, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled through MLIR to GPU code (NVIDIA primarily) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — GPU kernel practice, Python hosting, MLIR compilation : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — PyTorch 2.0's compiled kernels (torch.compile) ride on it : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « AI-kernel DSL family (CUDA's Python-native cousin) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « writing fast GPU kernels without writing CUDA C++ » : quels problèmes y résout Triton, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du GPU

- Le GPU dans Triton : que signifie écrire pour mille cœurs — et qu'est-ce que le modèle de programmation efface ?
- Où passe la frontière entre le langage et l'architecture — et qui la dessine ?

#### L'angle du tableau

- Le tableau dans Triton : que change le fait de penser en tableaux — et où commence la difficulté ?
- Que doit savoir un programmeur pour écrire juste — et le langage le lui fait-il savoir ?

#### L'angle de l'IA

- L'ère de l'IA dans Triton : que devient un langage quand le modèle devient l'interlocuteur ?
- Qu'est-ce que l'IA change à la syntaxe — et qu'est-ce qu'elle ne changera pas ?

## Ce qui reste à préciser

- La datation — « Tillet's research prototype (2019); adopted and scaled by OpenAI from 2021 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — AI-kernel DSL family (CUDA's Python-native cousin), GPU kernel practice, Python hosting, MLIR compilation — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

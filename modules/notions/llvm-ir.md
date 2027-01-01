---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — LLVM IR

Le sujet : LLVM IR — *the SSA dialect every modern compiler speaks underneath*. Le corpus le dit en ces termes : « The language compilers speak to compilers: a clean SSA textual form that any front-end can emit. »

Cette notion naît du corpus it-langs — la fiche `llvm-ir`
(`.draft/it-langs/llvm-ir.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « LLVM IR » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the SSA dialect every modern compiler speaks underneath ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2003 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Chris Lattner and Vikram Adve (University of Illinois) ? Que doit-il à ses auteurs et à leur milieu (University of Illinois Urbana-Champaign (USA)) ?
- Que sait-on de LLVM IR sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que LLVM IR cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'exécution — « compiled to native code by LLVM backends, or executed by its JIT » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, explicit (registers are SSA values) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the LLVM compiler infrastructure (llvm-as/llvm-dis for textual form) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « typed Static Single Assignment (SSA) intermediate language » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong, explicit (registers are SSA values) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit LLVM IR, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native code by LLVM backends, or executed by its JIT » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — GCC's RTL experience, SSA research of the 1990s : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Rust, Swift, Julia, Zig : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « compiler infrastructure family — the machine language of compilers » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « the shared target of every modern compiled language » : quels problèmes y résout LLVM IR, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — compiler infrastructure family — the machine language of compilers, GCC's RTL experience, SSA research of the 1990s, Rust — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

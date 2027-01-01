---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — WebAssembly (WAT/WASM)

Le sujet : WebAssembly (WAT/WASM) — *the universal sandboxed assembly (2017)*. Le corpus le dit en ces termes : « The universal machine language of the sandbox age: bytecode any language can compile to, any browser or runtime executes. »

Cette notion naît du corpus it-langs — la fiche `webassembly`
(`.draft/it-langs/webassembly.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « WebAssembly (WAT/WASM) » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the universal sandboxed assembly (2017) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2017 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — browser consortium (Google, Mozilla, Microsoft, Apple engineers) ? Que doit-il à ses auteurs et à leur milieu (W3C WebAssembly Working Group) ?
- Que sait-on de WebAssembly (WAT/WASM) sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que WebAssembly (WAT/WASM) cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://webassembly.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled from C/C++/Rust/... then executed by engines (V8, SpiderMonkey, standalone runtimes) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, linear memory + (since 2023) GC objects » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « browser engines and WASI runtimes (Wasmtime, WasmEdge) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « stack-machine bytecode with a textual format (WAT) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong, linear memory + (since 2023) GC objects » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit WebAssembly (WAT/WASM), et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled from C/C++/Rust/... then executed by engines (V8, SpiderMonkey, standalone runtimes) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — asm.js (its JS precursor), LLVM backends, PNaCl lessons : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — fast compute on the web, serverless edge runtimes (WASI), plugin systems (Envoy, shop tools) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « portable-IR family — the 'universal assembly' branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « near-native web modules » : quels problèmes y résout WebAssembly (WAT/WASM), et qu'y perd-il ?
- Le domaine « edge/serverless » : quels problèmes y résout WebAssembly (WAT/WASM), et qu'y perd-il ?
- Le domaine « sandboxed plugins » : quels problèmes y résout WebAssembly (WAT/WASM), et qu'y perd-il ?
- Le domaine « smart-contract chains » : quels problèmes y résout WebAssembly (WAT/WASM), et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du web

- Le web dans WebAssembly (WAT/WASM) : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

#### L'angle du jeu

- Le jeu dans WebAssembly (WAT/WASM) : que doit dire un langage au temps réel — et qu'est-ce que le cadre impose ?
- Qu'est-ce que le jeu pardonne au programme — et qu'est-ce qu'il ne pardonne jamais ?

## Ce qui reste à préciser

- La datation — « MVP announced March 2017; W3C recommendation 2019; WasmGC 2023 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — portable-IR family — the 'universal assembly' branch, asm.js (its JS precursor), LLVM backends, PNaCl lessons — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

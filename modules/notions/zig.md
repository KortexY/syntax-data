---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Zig

Le sujet : Zig — *C re-thought: explicit allocators, comptime, perfect cross-compilation*. Le corpus le dit en ces termes : « 'No hidden control flow, no hidden allocations': C's simplicity with modern tooling and comptime metaprogramming. »

Cette notion naît du corpus it-langs — la fiche `zig`
(`.draft/it-langs/zig.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Zig » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « C re-thought: explicit allocators, comptime, perfect cross-compilation ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2016 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Andrew Kelley and contributors ? Que doit-il à ses auteurs et à leur milieu (open source (USA, community-funded)) ?
- Que sait-on de Zig sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Zig cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « ziglang.org downloads; zig build » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://ziglang.org/learn/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled via LLVM to native code; cross-compiles trivially » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, explicit allocators — no hidden control flow » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « LLVM; explicit allocators passed as parameters; comptime generics » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative systems programming with comptime (compile-time execution) instead of macros » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong, explicit allocators — no hidden control flow » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Zig, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled via LLVM to native code; cross-compiles trivially » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C (target domain), Go (tooling philosophy), Rust (safety discourse) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Bun and TigerBeetle chose it, the C-interop renaissance : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C's direct successor branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « systems tooling » : quels problèmes y résout Zig, et qu'y perd-il ?
- Le domaine « databases » : quels problèmes y résout Zig, et qu'y perd-il ?
- Le domaine « JS runtimes » : quels problèmes y résout Zig, et qu'y perd-il ?
- Le domaine « C replacement projects » : quels problèmes y résout Zig, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle impératif

- L'impératif dans Zig : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de la métaprogrammation

- La macro dans Zig : que peut un programme qui écrit des programmes — et où s'arrête le raisonnable ?
- Qu'est-ce que la métaprogrammation rend lisible, et ce qu'elle rend invisible ?

#### L'angle du générique

- Le générique dans Zig : que paramètre-t-on — des types, des valeurs, des formes ?
- Que gagne-t-on à abstraire — et qu'est-ce que l'abstraction coûte à la lecture ?

#### L'angle des données

- Les données dans Zig : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

#### L'angle du système

- Le système dans Zig : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — C's direct successor branch, C (target domain), Go (tooling philosophy), Rust (safety discourse) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

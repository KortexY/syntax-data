---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Rust

Le sujet : Rust — *memory safety without GC — the ownership revolution (2015)*. Le corpus le dit en ces termes : « The ownership revolution: affine types make memory safety a compile-time proof instead of a garbage collector. »

Cette notion naît du corpus it-langs — la fiche `rust`
(`.draft/it-langs/rust.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Rust » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « memory safety without GC — the ownership revolution (2015) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2010 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Graydon Hoare and Mozilla's Rust team ? Que doit-il à ses auteurs et à leur milieu (Mozilla (USA)) ?
- Que sait-on de Rust sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Rust cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « rustup.rs installer; cargo new; play.rust-lang.org » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.rust-lang.org/learn : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled via LLVM to native code » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, affine (ownership and borrow checking) — memory safety without GC » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « LLVM backend; cargo build system; no runtime, no GC » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « multi-paradigm systems: imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « functional flavor » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « trait-based generics » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « fearless concurrency » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, affine (ownership and borrow checking) — memory safety without GC » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Rust, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled via LLVM to native code » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C++ (target domain), OCaml (its first compiler was written in it), ML/Cyclone (type ideas), Erlang (concurrency culture partly) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the safety-conscious systems wave, browsers' next engines (Servo lessons, components), Linux kernel modules, Windows kernel pieces : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C lineage meets ML type discipline » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « systems software » : quels problèmes y résout Rust, et qu'y perd-il ?
- Le domaine « CLI tools » : quels problèmes y résout Rust, et qu'y perd-il ?
- Le domaine « WebAssembly » : quels problèmes y résout Rust, et qu'y perd-il ?
- Le domaine « embedded » : quels problèmes y résout Rust, et qu'y perd-il ?
- Le domaine « crypto » : quels problèmes y résout Rust, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Rust : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle fonctionnel

- Le fonctionnel dans Rust : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Rust, et pourquoi le langage le garde-t-il ?

#### L'angle impératif

- L'impératif dans Rust : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle du générique

- Le générique dans Rust : que paramètre-t-on — des types, des valeurs, des formes ?
- Que gagne-t-on à abstraire — et qu'est-ce que l'abstraction coûte à la lecture ?

#### L'angle de la sûreté

- La sûreté dans Rust : contre quoi le langage protège-t-il — et à quelles libertés ?
- Qu'est-ce qu'un programme sûr — et qui en répond : le langage, l'outil, le programmeur ?

#### L'angle du système

- Le système dans Rust : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- La datation — « announced by Graydon Hoare at Mozilla 2010; 1.0 in May 2015 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — C lineage meets ML type discipline, C++ (target domain), OCaml (its first compiler was written in it), ML/Cyclone (type ideas) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

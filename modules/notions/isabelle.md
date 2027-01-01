---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Isabelle

Le sujet : Isabelle — *textbook-style proofs (Isar) and the verified seL4 kernel*. Le corpus le dit en ces termes : « Cambridge's proof assistant where the Isar language makes proofs read like textbook arguments. »

Cette notion naît du corpus it-langs — la fiche `isabelle`
(`.draft/it-langs/isabelle.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Isabelle » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « textbook-style proofs (Isar) and the verified seL4 kernel ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1986 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Lawrence Paulson (University of Cambridge) and Tobias Nipkow (TU Munich) ? Que doit-il à ses auteurs et à leur milieu (Cambridge (UK) / Munich (Germany)) ?
- Que sait-on de Isabelle sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Isabelle cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://isabelle.in.tum.de/documentation.html : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « the Isabelle/HOL kernel typechecks proofs; code generation to Haskell/OCaml/SML » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static via the HOL object logic » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « small trusted inference kernel; generated code runs natively » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « generic proof assistant » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « Isar proof language » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « object logics encoded (HOL, ZF, ...) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static via the HOL object logic » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Isabelle, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « the Isabelle/HOL kernel typechecks proofs; code generation to Haskell/OCaml/SML » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — LCF (Milner's meta-language tradition), ML : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the Archive of Formal Proofs, seL4's verified microkernel : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « proof-assistant family — the LCF-heritage branch » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « verified kernels (seL4) » : quels problèmes y résout Isabelle, et qu'y perd-il ?
- Le domaine « mathematics » : quels problèmes y résout Isabelle, et qu'y perd-il ?
- Le domaine « protocol verification » : quels problèmes y résout Isabelle, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la preuve

- La preuve dans Isabelle : que signifie qu'un programme prouve — et qui vérifie le vérificateur ?
- Que coûte la preuve, et qu'achète-t-elle ?

#### L'angle du générique

- Le générique dans Isabelle : que paramètre-t-on — des types, des valeurs, des formes ?
- Que gagne-t-on à abstraire — et qu'est-ce que l'abstraction coûte à la lecture ?

## Ce qui reste à préciser

- La datation — « Isar structured proof language added in the late 1990s; AFP library since 2004 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — proof-assistant family — the LCF-heritage branch, LCF (Milner's meta-language tradition), ML, the Archive of Formal Proofs — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

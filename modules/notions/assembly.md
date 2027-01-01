---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Assembly Language (generic)

Le sujet : Assembly Language (generic) — *the machine's own tongue, one dialect per CPU*. Le corpus le dit en ces termes : « The symbolic, human-readable form of a machine's instruction set: each mnemonic stands for essentially one hardware instruction, and every architecture has its own dialect. »

Cette notion naît du corpus it-langs — la fiche `assembly`
(`.draft/it-langs/assembly.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Assembly Language (generic) » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the machine's own tongue, one dialect per CPU ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1949 (pre-1950) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — emergent practice; early assemblers by David Wheeler (EDSAC), Stan Poley (SOAP) and others ? Que doit-il à ses auteurs et à leur milieu (worldwide (Cambridge UK, IBM USA, ...)) ?
- Que sait-on de Assembly Language (generic) sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Assembly Language (generic) cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'exécution — « assembled (each mnemonic maps essentially one-to-one to a machine instruction) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « none (raw words and registers; semantics defined per ISA) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « machine code of a specific instruction-set architecture » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « register-level » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « unstructured » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « none (raw words and registers; semantics defined per ISA) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Assembly Language (generic), et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « assembled (each mnemonic maps essentially one-to-one to a machine instruction) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — raw machine code : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — macro assemblers, the output target of early compilers : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « one dialect family per CPU architecture (x86-64, ARM64, RISC-V, ...) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « operating-system kernels » : quels problèmes y résout Assembly Language (generic), et qu'y perd-il ?
- Le domaine « bootloaders » : quels problèmes y résout Assembly Language (generic), et qu'y perd-il ?
- Le domaine « interrupt handlers » : quels problèmes y résout Assembly Language (generic), et qu'y perd-il ?
- Le domaine « embedded firmware » : quels problèmes y résout Assembly Language (generic), et qu'y perd-il ?
- Le domaine « reverse engineering » : quels problèmes y résout Assembly Language (generic), et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle impératif

- L'impératif dans Assembly Language (generic) : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

## Ce qui reste à préciser

- La datation — « symbolic assemblers appear with the first stored-program computers (EDSAC 'initial orders' 1949; SOAP 1955) » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — one dialect family per CPU architecture (x86-64, ARM64, RISC-V, ...), raw machine code, macro assemblers, the output target of early compilers — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

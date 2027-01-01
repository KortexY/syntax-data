---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — SystemVerilog

Le sujet : SystemVerilog — *the chip industry's design-and-verification monolith (2003)*. Le corpus le dit en ces termes : « Verilog industrialized: hardware description fused with an object-oriented verification language and assertion formalism. »

Cette notion naît du corpus it-langs — la fiche `systemverilog`
(`.draft/it-langs/systemverilog.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « SystemVerilog » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the chip industry's design-and-verification monolith (2003) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2003 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Accellera committee (Synopsys, Mentor, Cadence engineers) ? Que doit-il à ses auteurs et à leur milieu (Accellera / IEEE (USA)) ?
- Que sait-on de SystemVerilog sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que SystemVerilog cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.chipverify.com/systemverilog/systemverilog-tutorial : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « simulated (event-driven), synthesized to hardware, or formally verified » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong (2-state and 4-state types) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « commercial simulators/synthesizers (VCS, Questa, Vivado) and Verilator » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « hardware description plus verification (classes, constrained random, assertions SVA) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « static, strong (2-state and 4-state types) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit SystemVerilog, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « simulated (event-driven), synthesized to hardware, or formally verified » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Verilog (its base), VHDL, Superlog/Vera/C++ verification tools it absorbed : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the modern EDA verification stack, UVM methodology runs on its OOP layer : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « HDL family — the industrial consolidation » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « ASIC/FPGA design and — massively — chip verification testbenches » : quels problèmes y résout SystemVerilog, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du matériel

- Le matériel dans SystemVerilog : décrire un circuit — que doit dire le langage du temps, du fil, du signal ?
- La simulation et la synthèse disent-elles le même programme ?

#### L'angle de la concurrence

- La concurrence dans SystemVerilog : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

## Ce qui reste à préciser

- La datation — « Accellera standard 2003-2005; IEEE 1800-2005; current 1800-2023 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — HDL family — the industrial consolidation, Verilog (its base), VHDL, Superlog/Vera/C++ verification tools it absorbed — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

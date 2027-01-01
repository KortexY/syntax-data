---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — VHDL

Le sujet : VHDL — *the strict Ada of hardware description*. Le corpus le dit en ces termes : « The DoD's Ada-flavored hardware language: verbose, strict, and proud of it. »

Cette notion naît du corpus it-langs — la fiche `vhdl`
(`.draft/it-langs/vhdl.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « VHDL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the strict Ada of hardware description ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1983 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — TI, Intermetrics and IBM consortium for the VHSIC program ? Que doit-il à ses auteurs et à leur milieu (US Department of Defense program (USA)) ?
- Que sait-on de VHDL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que VHDL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « simulated (event-driven) or synthesized to hardware » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, very strict (enumerated std_logic with 9 values) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « synthesis and simulation toolchains (Vivado, Questa, GHDL) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « hardware description: strongly typed » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « concurrent/behavioral » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « Ada-flavored » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, very strict (enumerated std_logic with 9 values) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit VHDL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « simulated (event-driven) or synthesized to hardware » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Ada (syntax and type philosophy) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — safety-first FPGA/ASIC practice in Europe especially : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « HDL family (Ada branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « aerospace/defense chips » : quels problèmes y résout VHDL, et qu'y perd-il ?
- Le domaine « FPGA designs where formal rigor matters » : quels problèmes y résout VHDL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du matériel

- Le matériel dans VHDL : décrire un circuit — que doit dire le langage du temps, du fil, du signal ?
- La simulation et la synthèse disent-elles le même programme ?

#### L'angle de la concurrence

- La concurrence dans VHDL : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

## Ce qui reste à préciser

- La datation — « developed under the US DoD VHSIC program; IEEE 1076 standard 1987, revised through 2019 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — HDL family (Ada branch), Ada (syntax and type philosophy), safety-first FPGA/ASIC practice in Europe especially — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

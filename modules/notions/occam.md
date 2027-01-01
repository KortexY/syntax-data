---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — occam

Le sujet : occam — *CSP made executable — Go's philosophical grandparent*. Le corpus le dit en ces termes : « INMOS's language for the transputer: processes meet on channels, in CSP discipline made runnable. »

Cette notion naît du corpus it-langs — la fiche `occam`
(`.draft/it-langs/occam.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « occam » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « CSP made executable — Go's philosophical grandparent ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1983 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — David May (INMOS), with Tony Hoare's CSP as the theoretical basis ? Que doit-il à ses auteurs et à leur milieu (INMOS (UK)) ?
- Que sait-on de occam sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « dormant » : qu'est-ce qui dort — le langage, ses outils, ses usages ?
- Qu'est-ce qui réveillerait occam, et qu'est-ce que le réveil changerait ?

## Ce qu'il exige

- L'exécution — « compiled for the transputer (and later hosts) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « transputer machine code; modern KRoC/occam-pi toolchains » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « concurrent (processes and channels, CSP-style) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit occam, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled for the transputer (and later hosts) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Hoare's Communicating Sequential Processes : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — occam-pi (continuation), the channel-thinking that resurfaced in Go : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « CSP concurrency family (with Newsqueak, Alef, Limbo — Go's ancestors) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « parallel computing on transputer arrays » : quels problèmes y résout occam, et qu'y perd-il ?
- Le domaine « robotics » : quels problèmes y résout occam, et qu'y perd-il ?
- Le domaine « teaching concurrency » : quels problèmes y résout occam, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans occam : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle impératif

- L'impératif dans occam : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de l'enseignement

- L'enseignement dans occam : qu'est-ce qu'un bon premier langage — et que dit le choix de occam sur ceux qui l'apprennent ?
- Qu'est-ce que occam enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- Le statut « dormant » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — CSP concurrency family (with Newsqueak, Alef, Limbo — Go's ancestors), Hoare's Communicating Sequential Processes, occam-pi (continuation), the channel-thinking that resurfaced in Go — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

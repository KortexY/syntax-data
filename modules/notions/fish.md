---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Fish (friendly interactive shell)

Le sujet : Fish (friendly interactive shell) — *the shell that broke POSIX to be human (2005)*. Le corpus le dit en ces termes : « The shell that chose sanity over POSIX: autosuggestions, sane scripting variables, colors by default. »

Cette notion naît du corpus it-langs — la fiche `fish`
(`.draft/it-langs/fish.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Fish (friendly interactive shell) » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the shell that broke POSIX to be human (2005) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2005 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Axel Liljencrantz (then fish team) ? Que doit-il à ses auteurs et à leur milieu (open source (Sweden)) ?
- Que sait-on de Fish (friendly interactive shell) sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Fish (friendly interactive shell) cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- L'exécution — « interpreted » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, string-valued » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Unix process machinery » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative command language — a shell » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic, string-valued » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Fish (friendly interactive shell), et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — csh's interactivity lessons, the decision to be non-POSIX on purpose : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — interactive-shell renaissance (zsh plugins borrowed its autosuggestion UX) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « shell family (csh-descended comfort branch) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « daily interactive shell use » : quels problèmes y résout Fish (friendly interactive shell), et qu'y perd-il ?
- Le domaine « scripts where readability beats POSIX compliance » : quels problèmes y résout Fish (friendly interactive shell), et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle impératif

- L'impératif dans Fish (friendly interactive shell) : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle du shell

- Le shell dans Fish (friendly interactive shell) : qu'est-ce qu'un programme quand il orchestre d'autres programmes ?
- Que reste-t-il du langage quand les outils changent autour de lui ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — shell family (csh-descended comfort branch), csh's interactivity lessons, the decision to be non-POSIX on purpose, interactive-shell renaissance (zsh plugins borrowed its autosuggestion UX) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

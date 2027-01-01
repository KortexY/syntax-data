---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Lua

Le sujet : Lua — *the tiny language hidden inside games and databases (Brazil, 1993)*. Le corpus le dit en ces termes : « The Brazilian embeddable language: a whole clean scripting system in a couple hundred kilobytes, designed to hide inside C programs. »

Cette notion naît du corpus it-langs — la fiche `lua`
(`.draft/it-langs/lua.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Lua » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the tiny language hidden inside games and databases (Brazil, 1993) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1993 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Roberto Ierusalimschy, Luiz Henrique de Figueiredo and Waldemar Celes (PUC-Rio) ? Que doit-il à ses auteurs et à leur milieu (Pontifical Catholic University of Rio de Janeiro (Brazil)) ?
- Que sait-on de Lua sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Lua cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.lua.org/manual/5.4/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted (LuaJIT gives near-native speed) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong; values carry types not variables » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « tiny embeddable interpreter (~200 KB), register-based VM » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « procedural scripting with metatable-based extensibility (prototypes, OOP by convention) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic, strong; values carry types not variables » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Lua, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted (LuaJIT gives near-native speed) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Tecgraf's SOL predecessor, C embedding culture : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the game modding and config world (World of Warcraft, Roblox dialect Luau), Redis scripting, Nginx/OpenResty, Neovim : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « embedding scripting line (Tcl's rival, Portuguese school) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « game scripting » : quels problèmes y résout Lua, et qu'y perd-il ?
- Le domaine « embedded configuration » : quels problèmes y résout Lua, et qu'y perd-il ?
- Le domaine « extension layers of C systems » : quels problèmes y résout Lua, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans Lua : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle procédural

- La procédure dans Lua : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle de la configuration

- La configuration dans Lua : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

#### L'angle des données

- Les données dans Lua : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

#### L'angle du jeu

- Le jeu dans Lua : que doit dire un langage au temps réel — et qu'est-ce que le cadre impose ?
- Qu'est-ce que le jeu pardonne au programme — et qu'est-ce qu'il ne pardonne jamais ?

## Ce qui reste à préciser

- La datation — « designed at PUC-Rio 1993; Lua 5.x is the long-lived modern line » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — embedding scripting line (Tcl's rival, Portuguese school), Tecgraf's SOL predecessor, C embedding culture, the game modding and config world (World of Warcraft, Roblox dialect Luau) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

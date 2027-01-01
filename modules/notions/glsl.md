---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — GLSL

Le sujet : GLSL — *the vector-typed C that paints every game's pixels*. Le corpus le dit en ces termes : « The C-shaped language in which every pixel is reasoned about: vector types, swizzling (.xyzw), and thousands of GPU threads. »

Cette notion naît du corpus it-langs — la fiche `glsl`
(`.draft/it-langs/glsl.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « GLSL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the vector-typed C that paints every game's pixels ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2004 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — OpenGL Architecture Review Board / Khronos ? Que doit-il à ses auteurs et à leur milieu (Khronos Group (industry consortium)) ?
- Que sait-on de GLSL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que GLSL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://registry.khronos.org/OpenGL/refpages/gl4/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled by GPU drivers at runtime into hardware microcode » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, with GPU-precision qualifiers » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « GPU driver compilers inside OpenGL/Vulkan pipelines » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « C-family shading language: vertex/fragment/compute stages » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « vector and matrix types native » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, with GPU-precision qualifiers » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit GLSL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled by GPU drivers at runtime into hardware microcode » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C, RenderMan shading language, Cg research : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — HLSL/WGSL design, the entire real-time graphics discipline : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « shader family (with HLSL, Cg, MSL, WGSL as siblings) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « games » : quels problèmes y résout GLSL, et qu'y perd-il ?
- Le domaine « visualizations » : quels problèmes y résout GLSL, et qu'y perd-il ?
- Le domaine « creative coding (shadertoy culture) » : quels problèmes y résout GLSL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du GPU

- Le GPU dans GLSL : que signifie écrire pour mille cœurs — et qu'est-ce que le modèle de programmation efface ?
- Où passe la frontière entre le langage et l'architecture — et qui la dessine ?

#### L'angle du tableau

- Le tableau dans GLSL : que change le fait de penser en tableaux — et où commence la difficulté ?
- Que doit savoir un programmeur pour écrire juste — et le langage le lui fait-il savoir ?

#### L'angle du système

- Le système dans GLSL : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

#### L'angle du jeu

- Le jeu dans GLSL : que doit dire un langage au temps réel — et qu'est-ce que le cadre impose ?
- Qu'est-ce que le jeu pardonne au programme — et qu'est-ce qu'il ne pardonne jamais ?

## Ce qui reste à préciser

- La datation — « ARB shading extensions ~2002-2003; core in OpenGL 2.0 (2004) » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — shader family (with HLSL, Cg, MSL, WGSL as siblings), C, RenderMan shading language, Cg research — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

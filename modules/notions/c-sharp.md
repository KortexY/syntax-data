---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — C#

Le sujet : C# — *Delphi's heir on the .NET VM — Java's great rival*. Le corpus le dit en ces termes : « Hejlsberg's Java answer, built on Delphi's designer instincts: properties, delegates and events from birth, then LINQ which smuggled functional programming into the enterprise mainstream. »

Cette notion naît du corpus it-langs — la fiche `c-sharp`
(`.draft/it-langs/c-sharp.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « C# » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Delphi's heir on the .NET VM — Java's great rival ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2000 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Anders Hejlsberg's team (Microsoft) ? Que doit-il à ses auteurs et à leur milieu (Microsoft (USA)) ?
- Que sait-on de C# sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que C# cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « .NET SDK (dotnet); Visual Studio or VS Code/Rider » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://learn.microsoft.com/dotnet/csharp/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to CIL bytecode; JIT on the CLR » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, nominal, with var/type inference » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the CLR/.NET runtime; Mono/Game platforms for games (Unity scripting) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « object-oriented » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « with strong functional LINQ features » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, nominal, with var/type inference » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit C#, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to CIL bytecode; JIT on the CLR » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C++, Java (rival blueprint), Delphi (Hejlsberg's prior language) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Java (fierce mutual feature exchange ever since), Kotlin, Swift (surface taste partly) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C-syntax family on a managed VM » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « enterprise software » : quels problèmes y résout C#, et qu'y perd-il ?
- Le domaine « web APIs » : quels problèmes y résout C#, et qu'y perd-il ?
- Le domaine « games (Unity) » : quels problèmes y résout C#, et qu'y perd-il ?
- Le domaine « desktop apps » : quels problèmes y résout C#, et qu'y perd-il ?
- Le domaine « cross-platform .NET services » : quels problèmes y résout C#, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans C# : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans C#, et pourquoi le langage le garde-t-il ?

#### L'angle objet

- L'objet dans C# : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans C# : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle du web

- Le web dans C# : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

#### L'angle du jeu

- Le jeu dans C# : que doit dire un langage au temps réel — et qu'est-ce que le cadre impose ?
- Qu'est-ce que le jeu pardonne au programme — et qu'est-ce qu'il ne pardonne jamais ?

## Ce qui reste à préciser

- La datation — « spec 2000; shipped with .NET Framework 1.0 in 2002; C# 12 era » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — C-syntax family on a managed VM, C++, Java (rival blueprint), Delphi (Hejlsberg's prior language) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

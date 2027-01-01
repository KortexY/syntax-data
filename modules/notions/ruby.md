---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Ruby

Le sujet : Ruby — *programmer happiness as a design goal — then Rails happened*. Le corpus le dit en ces termes : « Matz's language 'designed for programmer happiness': pure object orientation from Smalltalk, pragmatism from Perl, and blocks that make iteration read like English. »

Cette notion naît du corpus it-langs — la fiche `ruby`
(`.draft/it-langs/ruby.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Ruby » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « programmer happiness as a design goal — then Rails happened ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1995 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Yukihiro 'Matz' Matsumoto ? Que doit-il à ses auteurs et à leur milieu (Japan (Matz's solo project)) ?
- Que sait-on de Ruby sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Ruby cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « rbenv/rvm + ruby; gem install rails » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.ruby-lang.org/en/documentation/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted (YARV bytecode VM in modern versions) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong, duck-typed » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Ruby interpreter (CRuby); alternative Rubinius/JRuby lineages » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « pure object-oriented » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « with blocks and metaprogramming » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong, duck-typed » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Ruby, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted (YARV bytecode VM in modern versions) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Smalltalk (pure objects), Perl (practical scripting), Lisp (blocks), Python (partly, mutual) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Rails' DSL culture (Ruby itself as DSL material), Crystal, Elixir (syntax borrowed) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Smalltalk + Perl synthesis » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « web applications (Rails) » : quels problèmes y résout Ruby, et qu'y perd-il ?
- Le domaine « DevOps tooling (Chef, Vagrant) » : quels problèmes y résout Ruby, et qu'y perd-il ?
- Le domaine « DSLs » : quels problèmes y résout Ruby, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans Ruby : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans Ruby : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle de la métaprogrammation

- La macro dans Ruby : que peut un programme qui écrit des programmes — et où s'arrête le raisonnable ?
- Qu'est-ce que la métaprogrammation rend lisible, et ce qu'elle rend invisible ?

#### L'angle du web

- Le web dans Ruby : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « announced 1995; Ruby on Rails (2004) drove its global wave » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Smalltalk + Perl synthesis, Smalltalk (pure objects), Perl (practical scripting), Lisp (blocks) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

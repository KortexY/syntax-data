---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Perl

Le sujet : Perl — *the duct tape of the early web — regex-native scripting*. Le corpus le dit en ces termes : « Larry Wall's linguistic language — designed like a natural language, with idioms, context and sigils, plus regexes at its heart. »

Cette notion naît du corpus it-langs — la fiche `perl`
(`.draft/it-langs/perl.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Perl » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the duct tape of the early web — regex-native scripting ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1987 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Larry Wall ? Que doit-il à ses auteurs et à leur milieu (USA (NASA/JPL engineer's project)) ?
- Que sait-on de Perl sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Perl cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « system perl or perlbrew; cpanm for modules » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://perldoc.perl.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, with contexts and sigils ($ @ %) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the perl interpreter with CPAN — the first great module ecosystem » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « multi-paradigm scripting: procedural with functional spices » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « regex-native » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, with contexts and sigils ($ @ %) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Perl, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C, sed, awk, shell : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — PHP, Ruby (partly), JavaScript's Perl-style regexes, Python's rise partly as its rival : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Unix text-tool lineage industrialized (awk/sed/sh synthesized) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « CGI-era web » : quels problèmes y résout Perl, et qu'y perd-il ?
- Le domaine « sysadmin automation » : quels problèmes y résout Perl, et qu'y perd-il ?
- Le domaine « bioinformatics (early genomics pipelines) » : quels problèmes y résout Perl, et qu'y perd-il ?
- Le domaine « text wrangling » : quels problèmes y résout Perl, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle fonctionnel

- Le fonctionnel dans Perl : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Perl, et pourquoi le langage le garde-t-il ?

#### L'angle procédural

- La procédure dans Perl : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle du motif

- Le motif dans Perl : que sait décrire une expression régulière — et où s'arrête son pouvoir ?
- Qu'est-ce que le motif demande à son moteur — et que lui doit-il ?

#### L'angle du web

- Le web dans Perl : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « Perl 5 (1994) was the great leap; Raku split off as a sibling in 2015 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Unix text-tool lineage industrialized (awk/sed/sh synthesized), C, sed, awk — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

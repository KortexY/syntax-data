---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — PHP

Le sujet : PHP — *the server-side language that quietly powers the web's long tail*. Le corpus le dit en ces termes : « The template that became a language: code embedded in HTML, shipped to make Lerdorf's home page dynamic. »

Cette notion naît du corpus it-langs — la fiche `php`
(`.draft/it-langs/php.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « PHP » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the server-side language that quietly powers the web's long tail ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1995 (1990s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Rasmus Lerdorf, then the Zend pair Andi Gutmans and Zeev Suraski ? Que doit-il à ses auteurs et à leur milieu (personal project, then Israel (Zend)) ?
- Que sait-on de PHP sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que PHP cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « php from your distribution; composer for packages; XAMPP as classic bundle » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.php.net/docs.php : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « interpreted (with opcache; JIT since PHP 8) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, weak coercions (tightened progressively in PHP 8) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the Zend engine; PHP-FPM behind web servers » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « procedural and object-oriented (since PHP 5) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « templating-first » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, weak coercions (tightened progressively in PHP 8) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit PHP, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted (with opcache; JIT since PHP 8) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C (implementation), Perl (syntax feel), CGI embedding model : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — a majority of the web's long tail: WordPress, Wikipedia, Facebook's early era (pre-Hack) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « web template scripting line (Perl-flavored) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « web sites and CMSs (WordPress powers a huge share of the web) » : quels problèmes y résout PHP, et qu'y perd-il ?
- Le domaine « internal apps » : quels problèmes y résout PHP, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans PHP : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans PHP : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle procédural

- La procédure dans PHP : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle du générique

- Le générique dans PHP : que paramètre-t-on — des types, des valeurs, des formes ?
- Que gagne-t-on à abstraire — et qu'est-ce que l'abstraction coûte à la lecture ?

#### L'angle du balisage

- Le balisage dans PHP : que structure-t-il, et qui le transforme — navigateur, générateur, œil humain ?
- Quelle sémantique le balisage porte-t-il, et laquelle lui manque ?

#### L'angle du web

- Le web dans PHP : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- La datation — « PHP/FI 1995; the Zend rewrite (PHP 3) 1998; PHP 8 era with JIT » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — web template scripting line (Perl-flavored), C (implementation), Perl (syntax feel), CGI embedding model — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

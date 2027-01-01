---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Backus-Naur Form (BNF)

Le sujet : Backus-Naur Form (BNF) — *the notation that defines all other languages*. Le corpus le dit en ces termes : « The metalanguage used to define syntax, first used to specify ALGOL 60. »

Cette notion naît du corpus it-langs — la fiche `bnf`
(`.draft/it-langs/bnf.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Backus-Naur Form (BNF) » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the notation that defines all other languages ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- La fiche dit le langage non exécutable : notation, format ou modèle — qui donc l'interprète, et où vit sa sémantique ?
- Qu'est-ce qu'un langage qui ne calcule pas — et à quel régime se reconnaît-il : décrire, contraindre, échanger, présenter ?
- Né en 1959 (1950s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — John Backus; extended and popularized by Peter Naur ? Que doit-il à ses auteurs et à leur milieu (ACM/ALGOL committee context (USA / Denmark)) ?
- Que sait-on de Backus-Naur Form (BNF) sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Backus-Naur Form (BNF) cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'exécution — « none — pure notation, consumed by parser generators and humans » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « n/a (metalanguage) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « describes the syntax of other languages » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative grammar notation » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « n/a (metalanguage) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Backus-Naur Form (BNF), et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « none — pure notation, consumed by parser generators and humans » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Chomsky's formal grammars (1956) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — EBNF, Yacc grammars, every language standard's syntax section : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « grammar-specification family (EBNF, syntax diagrams, PEG descend from it) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « language specification » : quels problèmes y résout Backus-Naur Form (BNF), et qu'y perd-il ?
- Le domaine « parser generators » : quels problèmes y résout Backus-Naur Form (BNF), et qu'y perd-il ?
- Le domaine « standards documents » : quels problèmes y résout Backus-Naur Form (BNF), et qu'y perd-il ?
- Le domaine « teaching » : quels problèmes y résout Backus-Naur Form (BNF), et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans Backus-Naur Form (BNF) : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de l'enseignement

- L'enseignement dans Backus-Naur Form (BNF) : qu'est-ce qu'un bon premier langage — et que dit le choix de Backus-Naur Form (BNF) sur ceux qui l'apprennent ?
- Qu'est-ce que Backus-Naur Form (BNF) enseigne malgré lui — et qu'est-ce qu'il empêche d'apprendre ?

## Ce qui reste à préciser

- La datation — « Backus's 1959 presentation; adopted for the ALGOL 60 report with Naur's edits (1963) » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — grammar-specification family (EBNF, syntax diagrams, PEG descend from it), Chomsky's formal grammars (1956), EBNF, Yacc grammars — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

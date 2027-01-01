---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — COBOL

Le sujet : COBOL — *the business mainframe backbone since 1959*. Le corpus le dit en ces termes : « Common Business-Oriented Language, standardized from 1959 to make programs readable across machines and administrations. »

Cette notion naît du corpus it-langs — la fiche `cobol`
(`.draft/it-langs/cobol.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « COBOL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the business mainframe backbone since 1959 ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1959 (1950s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — CODASYL committee, building on Grace Hopper's FLOW-MATIC lineage; Jean E. Sammet a central figure ? Que doit-il à ses auteurs et à leur milieu (CODASYL / US Department of Defense (USA)) ?
- Que sait-on de COBOL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que COBOL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « GnuCOBOL (cobc), IBM Enterprise COBOL, Micro Focus Visual COBOL » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.ibm.com/docs/en/cobol-zos/current : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, very granular data typing (PICTURE clauses) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « mainframe machine code (IBM Z); JVM since COBOL 2002; GnuCOBOL compiles through C » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « procedural » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « record-oriented » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « object-oriented since COBOL 2002 » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, very granular data typing (PICTURE clauses) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit COBOL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — FLOW-MATIC : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — PL/I (record concepts), RPG (business report lineage) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « business-data line (FLOW-MATIC to COBOL) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « banking cores » : quels problèmes y résout COBOL, et qu'y perd-il ?
- Le domaine « insurance » : quels problèmes y résout COBOL, et qu'y perd-il ?
- Le domaine « government systems » : quels problèmes y résout COBOL, et qu'y perd-il ?
- Le domaine « payroll » : quels problèmes y résout COBOL, et qu'y perd-il ?
- Le domaine « mainframe batch » : quels problèmes y résout COBOL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle objet

- L'objet dans COBOL : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans COBOL : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle procédural

- La procédure dans COBOL : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

## Ce qui reste à préciser

- La datation — « CODASYL design 1959; first COBOL compilers 1960; current standard COBOL 2023 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — business-data line (FLOW-MATIC to COBOL), FLOW-MATIC, PL/I (record concepts), RPG (business report lineage) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

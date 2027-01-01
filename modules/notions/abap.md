---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — ABAP

Le sujet : ABAP — *the ERP language inside every SAP system*. Le corpus le dit en ces termes : « The language living inside SAP systems: report events, screens, and database access woven into the application server. »

Cette notion naît du corpus it-langs — la fiche `abap`
(`.draft/it-langs/abap.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « ABAP » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the ERP language inside every SAP system ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1983 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — SAP SE (Germany) ? Que doit-il à ses auteurs et à leur milieu (SAP, Walldorf (Germany)) ?
- Que sait-on de ABAP sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que ABAP cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'exécution — « interpreted and partially compiled inside the SAP NetWeaver/ABAP platform » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, dictionary (DDIC) driven » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the SAP application server runtime (with its own database interface) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « procedural » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « event-driven (report/screen language) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « object-oriented since 1999 » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, dictionary (DDIC) driven » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit ABAP, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « interpreted and partially compiled inside the SAP NetWeaver/ABAP platform » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — COBOL-era reporting, Pascal-style control flow, SQL embedding : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — an entire SAP ecosystem profession : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « business 4GL line (COBOL-era business needs, database-embedded) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « ERP: finance » : quels problèmes y résout ABAP, et qu'y perd-il ?
- Le domaine « logistics » : quels problèmes y résout ABAP, et qu'y perd-il ?
- Le domaine « HR inside SAP installations worldwide » : quels problèmes y résout ABAP, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans ABAP : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle objet

- L'objet dans ABAP : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans ABAP : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle procédural

- La procédure dans ABAP : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle des données

- Les données dans ABAP : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- La datation — « ABAP/4 through the R/3 era; ABAP Objects 1999+ » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de programme d'accueil (« Hello, World! »), ni de consigne d'installation, ni de lien de documentation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — business 4GL line (COBOL-era business needs, database-embedded), COBOL-era reporting, Pascal-style control flow, SQL embedding — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Ada

Le sujet : Ada — *the safety-critical language named after the first programmer*. Le corpus le dit en ces termes : « The language the Pentagon commissioned to stop the Babel of military avionics code: strong typing, built-in concurrency, and a compiler that argues with you before the hardware does. »

Cette notion naît du corpus it-langs — la fiche `ada`
(`.draft/it-langs/ada.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Ada » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the safety-critical language named after the first programmer ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1980 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Jean Ichbiah's CII Honeywell Bull team for the US Department of Defense; later maintained by the Ada community ? Que doit-il à ses auteurs et à leur milieu (US DoD competition, European-led design (France)) ?
- Que sait-on de Ada sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Ada cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « GNAT/GCC (gnatmake, gprbuild), Alire package manager » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://learn.adacore.com/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to native code » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, with design-by-contract flavor (subtypes, predicates) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « GNAT (GCC) and commercial compilers; runs on bare metal, RTEMS, certified runtimes » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « procedural » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « object-oriented (Ada 95+) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « concurrent (tasking built in) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, with design-by-contract flavor (subtypes, predicates) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Ada, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native code » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Pascal, the DoD's requirements for reliability and concurrency : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — safety-critical practice worldwide, SPARK (its verifiable subset), some visibility-model echoes in Java : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Pascal/Algol W branch, industrialized » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « avionics » : quels problèmes y résout Ada, et qu'y perd-il ?
- Le domaine « rail signaling » : quels problèmes y résout Ada, et qu'y perd-il ?
- Le domaine « space systems (Ariane's software culture) » : quels problèmes y résout Ada, et qu'y perd-il ?
- Le domaine « defense » : quels problèmes y résout Ada, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Ada : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle objet

- L'objet dans Ada : classes, prototypes, héritage, messages — quel modèle tient lieu de réalité ?
- Que se passe-t-il quand l'héritage ne suffit pas — et le langage offre-t-il une autre route ?

#### L'angle impératif

- L'impératif dans Ada : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

#### L'angle procédural

- La procédure dans Ada : que découpe-t-elle — et qu'est-ce que le découpage cache ?
- Qu'est-ce qu'une bonne procédure — et qui, du langage ou du programmeur, en décide ?

#### L'angle du système

- Le système dans Ada : qu'est-ce que programmer près de la machine — et que faut-il abandonner pour y rester ?
- Qu'est-ce que le langage doit cacher du matériel — et qu'est-ce qu'il doit montrer ?

## Ce qui reste à préciser

- La datation — « named in 1979 after Ada Lovelace; MIL-STD-1815 1983; Ada 95 through Ada 2022 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Pascal/Algol W branch, industrialized, Pascal, the DoD's requirements for reliability and concurrency, safety-critical practice worldwide — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

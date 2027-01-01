---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Go

Le sujet : Go — *Unix philosophy reborn for the cloud — goroutines and one static binary*. Le corpus le dit en ces termes : « Pike and Thompson's 'less is more' systems language: compile fast, ship one static binary, and make concurrency a language feature again. »

Cette notion naît du corpus it-langs — la fiche `go`
(`.draft/it-langs/go.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Go » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Unix philosophy reborn for the cloud — goroutines and one static binary ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2009 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Robert Griesemer, Rob Pike and Ken Thompson (Google) ? Que doit-il à ses auteurs et à leur milieu (Google (USA)) ?
- Que sait-on de Go sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Go cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « go install / official toolchain; go.dev playground » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://go.dev/doc/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to native static binaries (fast compilation by design) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « static, strong, deliberately minimal » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « native code; its runtime embeds scheduler, GC and netpoller in every binary » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « imperative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « structural typing via interfaces » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « CSP concurrency (goroutines and channels) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « static, strong, deliberately minimal » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Go, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to native static binaries (fast compilation by design) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — C (surface), Oberon/Modula-2 (declaration and module taste), Newsqueak/Alef/Limbo (channels and CSP) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the cloud-native infrastructure stack (Docker, Kubernetes, most CNCF projects), Rust (partly as counter-inspiration), V and Zig (philosophical descendants) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « C-syntax family with Oberon/Modula taste and CSP concurrency » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « cloud infrastructure » : quels problèmes y résout Go, et qu'y perd-il ?
- Le domaine « CLIs » : quels problèmes y résout Go, et qu'y perd-il ?
- Le domaine « network services » : quels problèmes y résout Go, et qu'y perd-il ?
- Le domaine « DevOps tooling » : quels problèmes y résout Go, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Go : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle impératif

- L'impératif dans Go : quel ordre, quels effets, quel contrôle — et que fait l'état dans les programmes ?
- Jusqu'où l'impératif structure-t-il la pensée du programmeur — et que reste-t-il quand l'ordre s'efface ?

## Ce qui reste à préciser

- La datation — « announced November 2009; 1.0 in 2012 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — C-syntax family with Oberon/Modula taste and CSP concurrency, C (surface), Oberon/Modula-2 (declaration and module taste), Newsqueak/Alef/Limbo (channels and CSP) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

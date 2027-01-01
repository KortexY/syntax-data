---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Erlang

Le sujet : Erlang — *nine-nines concurrency from the telecom world (BEAM, 1986)*. Le corpus le dit en ces termes : « Ericsson's answer to nine-nines telephony: millions of tiny processes, message passing, supervision trees, and crashes treated as data. »

Cette notion naît du corpus it-langs — la fiche `erlang`
(`.draft/it-langs/erlang.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Erlang » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « nine-nines concurrency from the telecom world (BEAM, 1986) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 1986 (1980s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Joe Armstrong, Robert Virding and Mike Williams (Ericsson Computer Science Laboratory) ? Que doit-il à ses auteurs et à leur milieu (Ericsson (Sweden)) ?
- Que sait-on de Erlang sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Erlang cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « escript/erl, rebar3, or Elixir's mix; try on erlang.org » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://www.erlang.org/docs : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to BEAM bytecode » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the BEAM VM with preemption and supervision trees (OTP) » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « concurrent (actor-style processes) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « fault-tolerant ('let it crash') » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Erlang, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to BEAM bytecode » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Prolog (syntax surface), telecom fault-tolerance requirements : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Elixir, Gleam, LFE, the actor-model wave (Akka's popularity owes partly to Erlang) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Prolog-syntax functional family; concurrency culture of its own » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « telecom switches » : quels problèmes y résout Erlang, et qu'y perd-il ?
- Le domaine « messaging back-ends (WhatsApp, Discord) » : quels problèmes y résout Erlang, et qu'y perd-il ?
- Le domaine « queues (RabbitMQ) » : quels problèmes y résout Erlang, et qu'y perd-il ?
- Le domaine « high-availability systems » : quels problèmes y résout Erlang, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Erlang : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle logique

- La logique dans Erlang : faits, règles, requêtes — qu'est-ce qu'un programme, et qu'est-ce qu'une question ?
- Que garantit la terminaison, et qu'est-ce que la garantie coûte ?

#### L'angle fonctionnel

- Le fonctionnel dans Erlang : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Erlang, et pourquoi le langage le garde-t-il ?

## Ce qui reste à préciser

- La datation — « designed 1985-86 at Ericsson CSL; open-sourced 1998 » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Prolog-syntax functional family; concurrency culture of its own, Prolog (syntax surface), telecom fault-tolerance requirements, Elixir — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

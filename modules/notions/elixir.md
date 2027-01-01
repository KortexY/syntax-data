---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — Elixir

Le sujet : Elixir — *Ruby's face on Erlang's body (Brazil, 2011)*. Le corpus le dit en ces termes : « Ruby's ergonomics on Erlang's nine-nines runtime: Jose Valim bolted friendly syntax, macros and tooling onto the BEAM. »

Cette notion naît du corpus it-langs — la fiche `elixir`
(`.draft/it-langs/elixir.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « Elixir » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « Ruby's face on Erlang's body (Brazil, 2011) ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2011 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Jose Valim (Plataformatec, Brazil) ? Que doit-il à ses auteurs et à leur milieu (Sao Paulo, Brazil) ?
- Que sait-on de Elixir sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que Elixir cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- L'installation — « asdf/elixir installer; mix new; try at elixir school online » : que suffit-elle à faire, et qu'exige-t-elle vraiment (outils, versions, dépendances) ?
- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://elixir-lang.org/getting-started/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « compiled to BEAM bytecode (Erlang's VM) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic, strong » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « the BEAM VM: millions of processes, supervision trees, OTP » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « functional » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « dynamic » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « concurrency-oriented (actors) on the BEAM » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic, strong » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit Elixir, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « compiled to BEAM bytecode (Erlang's VM) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — Erlang (the VM and semantics), Ruby (syntax and ergonomics), Clojure (tooling inspiration) : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Phoenix web framework, a new wave of BEAM adoption : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « Erlang/BEAM family — the friendly face » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « real-time web (chat, presence) » : quels problèmes y résout Elixir, et qu'y perd-il ?
- Le domaine « IoT back-ends » : quels problèmes y résout Elixir, et qu'y perd-il ?
- Le domaine « high-availability services » : quels problèmes y résout Elixir, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle de la concurrence

- La concurrence dans Elixir : tâches, acteurs, canaux, événements — quel modèle du temps propose-t-elle ?
- Qu'arrive-t-il à l'état partagé — le langage le protège-t-il ou le confie-t-il au programmeur ?

#### L'angle fonctionnel

- Le fonctionnel dans Elixir : fonctions de première classe, immuabilité, évaluation — qu'en prend-il, et jusqu'où ?
- Qu'est-ce qui reste mutable dans Elixir, et pourquoi le langage le garde-t-il ?

#### L'angle du web

- Le web dans Elixir : que veut dire écrire pour le navigateur — et qui décide de ce qui tourne ?
- Qu'est-ce que le web impose au langage — et qu'est-ce que le langage lui rend ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- Quels voisins mettre en regard — Erlang/BEAM family — the friendly face, Erlang (the VM and semantics), Ruby (syntax and ergonomics), Clojure (tooling inspiration) — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — PromQL

Le sujet : PromQL — *the vector algebra of monitoring and alerts*. Le corpus le dit en ces termes : « The language of 'is the service healthy': label-matched vector algebra over rolling windows. »

Cette notion naît du corpus it-langs — la fiche `promql`
(`.draft/it-langs/promql.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « PromQL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the vector algebra of monitoring and alerts ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- Le langage s'exécute : selon quel régime — et que signifie « exécuter » pour lui ?
- Qu'est-ce qu'un programme réussi — et qui le dit : la machine, le compilateur, l'utilisateur ?
- Né en 2015 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — SoundCloud / Prometheus team (community) ? Que doit-il à ses auteurs et à leur milieu (SoundCloud, then CNCF (Germany/USA)) ?
- Que sait-on de PromQL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que PromQL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://prometheus.io/docs/prometheus/latest/querying/basics/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « evaluated by Prometheus servers over time-series stores » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic (label-typed series) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Prometheus servers' TSDB » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « vector-oriented time-series queries (instant vectors, range vectors) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « dynamic (label-typed series) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit PromQL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by Prometheus servers over time-series stores » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — monitoring practice, Go's implementation, Borgmon's ideas at Google : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — the SRE alerting and dashboarding lingua franca (Grafana) : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « observability query family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « infrastructure monitoring » : quels problèmes y résout PromQL, et qu'y perd-il ?
- Le domaine « alerting rules » : quels problèmes y résout PromQL, et qu'y perd-il ?
- Le domaine « capacity dashboards » : quels problèmes y résout PromQL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle du tableau

- Le tableau dans PromQL : que change le fait de penser en tableaux — et où commence la difficulté ?
- Que doit savoir un programmeur pour écrire juste — et le langage le lui fait-il savoir ?

#### L'angle déclaratif

- Le déclaratif dans PromQL : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la requête

- La requête dans PromQL : que demande-t-on, à qui, et dans quelle langue ?
- Que se passe-t-il quand la requête devient programme — et qui décide de l'exécution ?

## Ce qui reste à préciser

- La datation — « Prometheus open-sourced 2012 (SoundCloud); PromQL stabilized through the CNCF era » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — observability query family, monitoring practice, Go's implementation, Borgmon's ideas at Google — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

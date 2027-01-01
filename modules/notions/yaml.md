---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — YAML

Le sujet : YAML — *the configuration language of cloud infrastructure*. Le corpus le dit en ces termes : « 'YAML Ain't Markup Language': configuration that reads like an outline and powers Kubernetes. »

Cette notion naît du corpus it-langs — la fiche `yaml`
(`.draft/it-langs/yaml.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « YAML » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « the configuration language of cloud infrastructure ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- La fiche dit le langage non exécutable : notation, format ou modèle — qui donc l'interprète, et où vit sa sémantique ?
- Qu'est-ce qu'un langage qui ne calcule pas — et à quel régime se reconnaît-il : décrire, contraindre, échanger, présenter ?
- Né en 2001 (2000s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — Oren Ben-Kiki, Clark Evans and Brian Ingerson ? Que doit-il à ses auteurs et à leur milieu (independent designers / YAML.org community) ?
- Que sait-on de YAML sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que YAML cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://yaml.org/ : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « none — parsed by YAML libraries (and Docker/Ansible/Kubernetes give it careers) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « n/a (typed by implicit/explicit tags; the 'Norway problem' is famous) » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « text parsed by libyaml-family parsers into native structures » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Le paradigme « human-readable configuration/data serialization (mappings, sequences, scalars, anchors) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?
- Ces paradigmes se combinent-ils — et à quelles conditions, à quels conflits ?

### Le typage

- Le typage se dit « n/a (typed by implicit/explicit tags; the 'Norway problem' is famous) » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit YAML, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « none — parsed by YAML libraries (and Docker/Ansible/Kubernetes give it careers) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — XML's data role, Perl data culture, plain-text email conventions : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Ansible playbooks, Kubernetes manifests, CI pipelines, OpenAPI specs : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « data-serialization family (ML/Perl heritage in its sigils) » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « configuration for nearly all modern infrastructure » : quels problèmes y résout YAML, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans YAML : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la sérialisation

- La sérialisation dans YAML : que préserve-t-elle d'une valeur, et qu'est-ce qui se perd en chemin ?
- Qu'est-ce qu'un format lisible — et à qui la lisibilité sert-elle ?

#### L'angle de la configuration

- La configuration dans YAML : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

#### L'angle des données

- Les données dans YAML : que signifie traiter la donnée — et où finit le langage, où commence le moteur ?
- Qu'est-ce qu'un langage de données doit dire de lui-même — et que doit-il laisser au schéma ?

## Ce qui reste à préciser

- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — data-serialization family (ML/Perl heritage in its sigils), XML's data role, Perl data culture, plain-text email conventions — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

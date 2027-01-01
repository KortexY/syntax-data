---
source: []        # aucune capture à ce jour — la notion naît du corpus it-langs
analyses: []      # aucune analyse processing à ce jour
updated: 2027-01-01
valid-until: 2027-02-01
---

# Notion — HCL

Le sujet : HCL — *infrastructure as declarative code — the Terraform tongue*. Le corpus le dit en ces termes : « The configuration language that taught clouds to be diffed and planned: declarative blocks describing infrastructure, evaluated into graphs of resources. »

Cette notion naît du corpus it-langs — la fiche `hcl`
(`.draft/it-langs/hcl.yaml`), matière première archivée au
brouillon. Aucune capture ne la sert encore : le questionnement précède
le terrain ; la première capture rouvrira ses questions à l'épreuve du réel.

## Le sujet

- Que nomme exactement « HCL » : un langage, une norme, une famille de dialectes, un outil ?
- Le corpus le résume d'un trait : « infrastructure as declarative code — the Terraform tongue ». Que dit cette formule — et que tait-elle ?
- Où s'arrête le sujet ? Quelles versions, quels standards, quels dialectes l'étude doit-elle tenir pour un seul langage ?
- Le résumé du corpus ouvre la matière : que recouvre chacune de ses affirmations — et lesquelles demandent une vérification au terrain ?

## Ce qu'il est

- La fiche dit le langage non exécutable : notation, format ou modèle — qui donc l'interprète, et où vit sa sémantique ?
- Qu'est-ce qu'un langage qui ne calcule pas — et à quel régime se reconnaît-il : décrire, contraindre, échanger, présenter ?
- Né en 2014 (2010s) : que marque cette date — une invention, une publication, un standard, une implémentation ?
- Qui signe le langage — HashiCorp (Mitchell Hashimoto and team) ? Que doit-il à ses auteurs et à leur milieu (HashiCorp (USA)) ?
- Que sait-on de HCL sans l'avoir pratiqué — et que seule la pratique apprend-elle ?
- Le statut « active » : qu'est-ce qui maintient un langage vivant — la norme, l'industrie, la communauté, le code ?
- Que faudrait-il pour que HCL cesse d'être actif — et le remarquerait-on à temps ?

## Ce qu'il exige

- Le « Hello, World! » canonique : que montre-t-il du minimum vital — et que cache-t-il de la difficulté réelle ?
- La documentation officielle — https://developer.hashicorp.com/terraform/language : qu'y apprend-on seul, et qu'est-ce qui exige une communauté ?
- L'exécution — « evaluated by Terraform and HashiCorp tools (none on its own) » : qu'impose-t-elle à qui écrit, et que rend-elle possible ou impossible ?
- Le typage — « dynamic values, schema-validated by the consuming tool » : que protège-t-il, qu'interdit-il, et à quel coût d'écriture ?
- Le socle — « Terraform/OpenTofu evaluation and their provider SDKs » : sur quoi le langage se tient, et que gagne-t-il (ou perd-il) à ce régime ?
- La syntaxe : quelle surface, quelle grammaire — que découvre la première lecture d'un programme, et qu'est-ce qui demande l'étude ?

## Ses angles

### Les paradigmes

- Le paradigme « declarative configuration with expressions (blocks, attributes, interpolation) » : que nomme-t-il exactement, et où le lit-on dans les constructions du langage ?

### Le typage

- Le typage se dit « dynamic values, schema-validated by the consuming tool » : statique ou dynamique, fort ou faible, inféré ou déclaré — que choisit HCL, et pourquoi ?
- Que se passe-t-il quand le typage échoue — à l'écriture, à la compilation, à l'exécution ?
- Le typage dessine-t-il les frontières du langage — ou n'est-il qu'une coutume d'écriture ?

### L'exécution et le socle

- Le régime d'exécution — « evaluated by Terraform and HashiCorp tools (none on its own) » — dessine-t-il la forme des programmes ?
- Quelle distance entre le texte et la machine — et qui la franchit : compilateur, interpréteur, machine virtuelle, le programmeur ?
- Que reste-t-il du langage quand on change d'implémentation — et que dit cette résistance de sa nature ?

### La généalogie

- Les ascendants nommés — the failings of JSON/YAML for ops, libucl ideas : que reprend-il d'eux, à quelle distance, et avec quelles ruptures ?
- Les descendants nommés — Terraform's entire infrastructure-as-code civilization, OpenTofu's fork keeps it : que lui doivent-ils — et que dit sa postérité de sa nature ?
- La parenté — « infrastructure-configuration family » — explique-t-elle le langage, ou ne fait-elle que le situer ?

### Les domaines

- Le domaine « cloud infrastructure declarations » : quels problèmes y résout HCL, et qu'y perd-il ?
- Ces domaines forment-ils un tout — et lequel manque à l'appel ?

### Les angles propres

#### L'angle déclaratif

- Le déclaratif dans HCL : que dit-on au langage, et que lui laisse-t-on décider ?
- Où passe la frontière entre décrire et calculer — et qui la franchit ?

#### L'angle de la configuration

- La configuration dans HCL : que règle-t-elle, et qui a le dernier mot — le fichier, l'outil, la valeur par défaut ?
- Qu'est-ce qu'une bonne configuration dit-elle d'elle-même — et que doit-elle taire ?

## Ce qui reste à préciser

- La datation — « HashiCorp Configuration Language, extracted from Terraform (2014) and Serf-era tooling » : quelle année faire foi, et pour quel événement ?
- Le statut « active » : à quelle échéance se re-vérifie-t-il — et quel signal le changerait ?
- La fiche ne porte ni de consigne d'installation — l'étude devra les cueillir au terrain.
- Quels voisins mettre en regard — infrastructure-configuration family, the failings of JSON/YAML for ops, libucl ideas, Terraform's entire infrastructure-as-code civilization — pour que la comparaison éclaire ?
- Aucune capture ne sert cette notion : quels usages réels manquent à l'étude — et la première capture saura-t-elle les dire ?
- La fraîcheur — `valid-until: 2027-02-01` : que faudra-t-il re-enquêter à l'échéance ?

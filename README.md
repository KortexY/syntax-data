# syntax-data
Managing data for syntax

Le vaste espace de données structurées et exploitables du projet
syntax. Le savoir entre de deux façons : la capture — un extrait de
conversation, consigné au dépôt privé des entrées brutes — et le
direct — inséré à la main, à `direct/`. Le point d'entrée du dépôt
est le catalogue des entrées directes `direct/_index.yaml` — on le
lit d'abord ; il mène à chaque entrée par son identifiant.

Le corpus `it-langs` (`direct/it-langs/`) est une entrée directe —
un dossier : une fiche YAML par langage (212 fiches, le catalogue
`_index.yaml` en tête), né du brouillon de la première chaîne. Il
rejoint la chaîne au passage du pipeline : le premier passage donne
ses propriétés à l'entrée, la transformation la sert et la marque
(`merged`, à l'index du dossier), et la notion qui en résulte est
toujours un seul fichier (`modules/notions/<slug>.md`). Les notions
d'alors — nées du corpus sans capture — se sont effacées avec le
dossier `modules/` : le passage les refera depuis l'entrée directe.

# syntax-data
Managing data for syntax

Le vaste espace de données structurées et exploitables du projet
syntax. Le point d'entrée des données est le catalogue
`modules/_index.yaml` — on le lit d'abord ; il mène à chaque notion par
son identifiant. Les notions (`modules/notions/`) questionnent les
langages du corpus — une notion par entrée, le questionnement qui
précède et gouverne le modèle. Le corpus brut `it-langs` vit au
brouillon (`.draft/it-langs/`), matière première des notions — des
notions sans capture, que la première capture rouvrira au terrain.

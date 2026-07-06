# dim_aos_territoires_engagement

**Dataset:** `dbt_reporting`

## Columns (8)

- intitule (string, "Intitulé de l'action ou du projet. NULL pour les cellules de conseil et d'orientation.")
- territoire (string, "Nom du territoire accompagné.")
- annees (string, "Année(s) de l'action.")
- categorie (string, "Catégorie de l'action (parcours individuel uniquement). NULL pour les projets partagés et cellules.")
- type_accompagnement (string, "Type d'accompagnement : 'Projet partagé', 'Parcours accompagnement' ou 'Cellule de conseil et d''orientation'.")
- insee_dep (string, "Code INSEE du département.")
- insee_reg (string, "Code INSEE de la région.")
- code_nat (string, "Code national (toujours 'FR'). Permet de filtrer toutes les lignes au niveau national.")

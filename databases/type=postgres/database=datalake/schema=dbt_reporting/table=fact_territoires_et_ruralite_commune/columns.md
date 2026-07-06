# fact_territoires_et_ruralite_commune

**Dataset:** `dbt_reporting`

## Columns (15)

- insee_com (string, "Code INSEE de la commune.")
- lib_com (string, "Libellé de la commune.")
- est_outre_mer (boolean, "Indique si la commune est située en outre-mer.")
- insee_dep (string, "Code INSEE du département.")
- lib_dep (string, "Libellé du département.")
- insee_reg (string, "Code INSEE de la région.")
- lib_reg (string, "Libellé de la région.")
- id_acv (string, "Identifiant du programme Action Cœur de Ville si la commune en fait partie, sinon NULL.")
- lib_acv (string, "Libellé du programme ACV de la commune.")
- id_pvd (string, "Identifiant du programme Petites Villes de Demain si la commune en fait partie, sinon NULL.")
- nb_ort (int32, "Nombre d'opérations de revitalisation du territoire (ORT) de la commune PVD.")
- id_va (string, "Identifiant Villages d'Avenir si la commune en fait partie, sinon NULL.")
- nb_cp (int32, "Nombre de conseillers de préfecture Villages d'Avenir affectés à la commune.")
- en_poste (boolean, "Indique si un conseiller de préfecture est actuellement en poste dans la commune.")
- financement (string, "Mode de financement du conseiller de préfecture Villages d'Avenir.")

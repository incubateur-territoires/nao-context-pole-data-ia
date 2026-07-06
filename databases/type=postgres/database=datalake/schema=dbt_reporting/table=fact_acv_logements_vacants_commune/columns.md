# fact_acv_logements_vacants_commune

**Dataset:** `dbt_reporting`

## Columns (14)

- insee_com (string, "Code INSEE de la commune.")
- id_acv (string, "Identifiant ACV.")
- lib_com (string, "Nom de la commune.")
- nccenr (string, "Alias de lib_com — nom de la commune (utilisé par les templates MDX).")
- lib_dep (string, "Libellé du département.")
- lib_reg (string, "Libellé de la région.")
- insee_dep (string, "Code INSEE du département.")
- insee_reg (string, "Code INSEE de la région.")
- annee (string, "Année de mesure.")
- nb_logements (int32, "Nombre total de logements.")
- nb_logements_vacants (int32, "Nombre de logements vacants depuis plus de 2 ans.")
- nb_logements_vacants_total (int32, "Nombre total de logements vacants.")
- tx_vacance_log (decimal, "Taux de vacance des logements (%).")
- taux (decimal, "Alias de tx_vacance_log (utilisé par les templates MDX).")

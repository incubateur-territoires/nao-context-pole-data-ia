# fact_acv_vacance_commerciale_commune

**Dataset:** `dbt_reporting`

## Columns (13)

- insee_com (string, "Code INSEE de la commune.")
- id_acv (string, "Identifiant ACV.")
- lib_com (string, "Nom de la commune.")
- nccenr (string, "Alias de lib_com — nom de la commune (utilisé par les templates MDX).")
- lib_dep (string, "Libellé du département.")
- lib_reg (string, "Libellé de la région.")
- insee_dep (string, "Code INSEE du département.")
- insee_reg (string, "Code INSEE de la région.")
- annee (string, "Année de mesure.")
- nb_emplacements_commerciaux (int32, "Nombre total d'emplacements commerciaux.")
- nb_emplacements_vacants (int32, "Nombre d'emplacements commerciaux vacants.")
- tx_vacance_commerciale (decimal, "Taux de vacance commerciale (%).")
- taux (decimal, "Alias de tx_vacance_commerciale (utilisé par les templates MDX).")

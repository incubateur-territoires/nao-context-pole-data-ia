# Architecture de données — pôle data ANCT

## Vue d'ensemble du pipeline

```
Sources (Grist, exports programmes, référentiels COG)
        │
        ▼
   PostgreSQL datalake  ──dbt (dbt-anct)──▶  schéma dbt_reporting
        │                                          │
        │                                          ▼
        │                                     PostgREST + openapi-filter
        │                                          │
        ▼                                          ▼
    Airflow (orchestration, DAG dbt_build)   Générateur de fiches (Next.js)
                                                    │
                                              Grist (maille commune/EPCI)
                                                    │
                                                    ▼
                                          Scaleway S3 → Edge → fiches.incubateur.anct.gouv.fr
```

## Composants et dépôts

| Dépôt (contexte nao) | Rôle |
|---|---|
| `dbt-anct` | Transformation SQL du datalake PostgreSQL. Modèles `staging/` → `marts/` → `reporting/` (schéma exposé `dbt_reporting`). Contient aussi l'image PostgREST qui expose `dbt_reporting` en API REST. |
| `generateur-fiches-anct` | Application Next.js qui génère les fiches territoriales (HTML + PDF) à partir de PostgREST (mailles région/département/national) et de Grist (mailles commune/EPCI). Templates MDX dans un dépôt séparé (`templates-fiches-anct`, non inclus dans ce contexte nao). |
| `airflow` | Orchestrateur (CeleryExecutor). Exécute quotidiennement (6h UTC) le DAG `dbt_build`, aussi déclenchable via l'API REST par la CI de `dbt-anct` après chaque déploiement d'image. |

## Base de données interrogée par l'agent nao

- **postgres-datalake** (type `postgres`), scope synchronisé : schéma
  `dbt_reporting` — les modèles finaux exposés par dbt, consommés par
  PostgREST et donc par le générateur de fiches. C'est la même surface de
  données que celle vue par l'application front, ce qui garantit que les
  réponses de l'agent restent cohérentes avec ce qui est affiché aux
  utilisateurs.
- Les couches `staging` et `marts` internes à dbt (avant `dbt_reporting`)
  ne sont pas synchronisées dans ce projet nao ; le code source de ces
  modèles reste consultable via le dépôt `dbt-anct` en contexte.

## Flux de déploiement (CI/CD, dbt-anct)

```
Commit sur main (dbt-anct)
  ├─ changement dbt   → build-dbt-image → trigger-airflow-dbt-build → Airflow exécute `dbt build`
  └─ changement postgrest → build-postgrest-image (déployé indépendamment)
```

## Conventions de nommage à connaître pour interroger les données

- Modèles de staging : `stg__<source>__<entité>` (ex. `stg__acv__communes`,
  `stg__referentiel__commune`).
- Modèles listant des communes INSEE : suffixe `_commune`
  (colonnes standard `insee_com`, `lib_com`, `insee_dep`, `lib_dep`,
  `insee_reg`, `lib_reg`) — permet le filtrage multi-maille homogène.
- Modèles listant des entités libres (projets, territoires nommés) :
  suffixe `_liste`.

# nao-context-pole-data-ia

Contexte [nao](https://docs.getnao.io) pour l'agent data du pôle data/IA de
l'ANCT.

## Périmètre

- **Base de données** : `postgres-datalake` (PostgreSQL), schéma
  `dbt_reporting` (indicateurs des programmes ANCT exposés par dbt/PostgREST).
- **Dépôts en contexte** :
  - [dbt-anct](https://gitlab.com/incubateur-territoires/startups/donnees-et-territoires/dbt-anct) — transformations dbt qui alimentent `dbt_reporting`.
  - [generateur-fiches-anct](https://gitlab.com/incubateur-territoires/startups/donnees-et-territoires/generateur-fiches-anct) — application de génération des fiches territoriales.
  - [airflow](https://gitlab.com/incubateur-territoires/startups/data/airflow) — orchestration des jobs dbt.
- **LLM** : Mistral.

Voir [docs/anct.md](docs/anct.md) pour le contexte métier (programmes,
référentiels, conventions) et [docs/architecture.md](docs/architecture.md)
pour l'architecture du pipeline de données.

## Démarrage

1. Exporter les variables d'environnement requises (voir `nao_config.yaml`) :
   `DATALAKE_DB_HOST`, `DATALAKE_DB_PORT`, `DATALAKE_DB_NAME`,
   `DATALAKE_DB_USER`, `DATALAKE_DB_PASSWORD`, `MISTRAL_API_KEY`.
2. `nao debug` — vérifier la connectivité base + LLM.
3. `nao sync` — synchroniser les métadonnées et cloner les dépôts de contexte.
4. `nao chat` — interroger l'agent.

## Structure

- `nao_config.yaml` — configuration warehouse, LLM, dépôts.
- `RULES.md` — règles de l'agent (générées/affinées via le skill nao `write-context-rules`).
- `databases/`, `repos/`, `docs/`, `semantics/`, `queries/`, `tests/` — contenu géré par nao (voir `.naoignore` / `.gitignore`).

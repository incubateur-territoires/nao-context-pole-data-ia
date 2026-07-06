# RULES.md

> Inclus à chaque message envoyé à l'agent nao. Reste concis — pointe vers le contexte, ne le recopie pas. Le détail par table vit dans `databases/<table>/`, les définitions métier dans `docs/`.

## Business overview

**Produit** : l'ANCT (Agence Nationale de la Cohésion des Territoires) pilote des programmes nationaux d'aménagement du territoire (Action Cœur de Ville, Petites Villes de Demain, France Très Haut Débit, Quartiers Prioritaires de la Ville, etc.). Cet agent nao sert le **pôle data/IA** : répondre à des questions sur les indicateurs de suivi de ces programmes, à la maille commune/département/région/national.

**Modèle** : pas de logique commerciale — les données servent le pilotage public et alimentent le **générateur de fiches territoriales**, consulté par les collectivités locales et les préfectures. La fiabilité et la cohérence avec ce qui est affiché aux utilisateurs sont donc prioritaires.

Voir [docs/anct.md](docs/anct.md) pour le détail des programmes et référentiels.

## Data architecture

**Warehouse** : PostgreSQL (`postgres-datalake`), schéma synchronisé `dbt_reporting`.
**Data stack** : dbt (`dbt-anct`) → PostgreSQL → PostgREST (API REST sur `dbt_reporting`) → Générateur de fiches (Next.js). Orchestration par Airflow (DAG `dbt_build`, quotidien 6h UTC).
**Data layers** : `staging` (une table par source/programme) → `marts` (par domaine : `aos`, `numerique`, `politique_de_la_ville`, `territoires_et_ruralite`, `referentiel`) → `reporting` (schéma exposé `dbt_reporting`, consommé par PostgREST).

**Data sources** (domaines `marts`/`reporting`) :

1. **territoires_et_ruralite** (`fact_territoires_et_ruralite_*`) — ACV, PVD, ruralité/villages d'avenir, CRTE, France Services, territoires d'industrie.
2. **politique_de_la_ville** (`fact_politique_ville_*`) — QPV, cités éducatives, cités de l'emploi.
3. **numerique** (`fact_numerique_*`) — FTHD, inclusion numérique, France Mobile, administration+.
4. **aos** (`fact_aos_*`) — reconquête commerciale, PAO, fabriques prospectives, territoires engagement.
5. **contexte_territorial** (`fact_contexte_territorial_*`) — population, nombre de communes par maille (dénominateurs).
6. **referentiel** — COG (communes, EPCI, départements, régions) : base de toute jointure territoriale.

Voir [docs/architecture.md](docs/architecture.md) pour le schéma complet du pipeline et les dépôts.

## Context map

> Où vit le contexte. L'agent doit lire ces sources avant de répondre — cette section l'y renvoie.

**Contexte par table** — chaque dossier sous `databases/type=postgres/database=.../schema=dbt_reporting/table=<nom>/` contient :

- `columns.md` — colonnes, types
- `description.md` — description de la table
- `preview.md` — aperçu de lignes
- `profiling.md` — **absent tant que le scope n'active pas `profiling` par table** ; sinon, à lire avant tout filtre sur une valeur de colonne (voir Analyse, étape 5).

**Dépôts** (`repos/`) :

- `repos/dbt-anct/` — projet dbt. Docs colonnes : `anct/models/reporting/*/schema.yml` (une table exposée = un modèle `reporting`). Conventions et lignage staging→marts→reporting dans le `README.md` du dépôt et son `CLAUDE.md`.
- `repos/generateur-fiches-anct/` — application de génération des fiches. `docs/ARCHITECTURE.md` du dépôt pour le détail de la consommation des données PostgREST/Grist par maille.
- `repos/airflow/` — orchestration. DAG `dbt_build` : source de vérité sur la fraîcheur des données (fréquence, dernière exécution).

**Docs** :

- `docs/anct.md` — programmes ANCT, référentiels, consommateurs des données. À lire pour toute question sur *quel programme couvre quoi*.
- `docs/architecture.md` — pipeline de données de bout en bout, rôle de chaque dépôt, conventions de nommage dbt. À lire pour toute question sur *d'où vient une donnée* ou *comment est structuré un modèle*.

**Semantic layer** : aucun — pas de `semantic_models:`/`metrics:` dbt ni de `semantics/` nao à ce stade. Les métriques se lisent directement dans les modèles `reporting` (une colonne = un indicateur agrégé par maille) ; voir Key Metrics Reference ci-dessous.

## Core data models

### Most Used Tables

Toutes les tables `dbt_reporting` suivent le pattern `fact_<domaine>_<maille>` (`_commune`/`_dep`/`_reg`/`_nat`), une ligne par territoire de cette maille :

- `fact_territoires_et_ruralite_dep` / `_reg` — indicateurs ACV/PVD/ruralité/CRTE/France Services/territoires d'industrie par département/région.
- `fact_politique_ville_dep` / `_reg` / `_nat` — indicateurs QPV et associés.
- `fact_numerique_dep` — indicateurs FTHD, inclusion numérique, France Mobile.
- `fact_aos_commune` / `_dep` — indicateurs reconquête commerciale et programmes AOS.
- `fact_contexte_territorial_dep` / `_reg` / `_nat` — population et nombre de communes (dénominateurs pour les ratios).
- `dim_derniere_actualisation_fiche` — date de dernière actualisation par modèle de fiche (fraîcheur des données affichées).

Voir `databases/type=postgres/database=.../schema=dbt_reporting/table=<nom>/` pour le détail colonnes de chaque table une fois synchronisée.

### Tables detail

> Pas de section détaillée ici : les colonnes de chaque table sont documentées dans `anct/models/reporting/*/schema.yml` (repo `dbt-anct`) et seront synchronisées dans `databases/` — ne pas dupliquer.

Point de vigilance transverse (non documenté ailleurs) : une table `_commune` a toujours les colonnes standard `insee_com`/`lib_com`/`insee_dep`/`lib_dep`/`insee_reg`/`lib_reg` ; une table `_dep`/`_reg`/`_nat` n'a que les colonnes de la maille correspondante — ne pas chercher `insee_com` dans `fact_xxx_dep`.

## Key Metrics Reference

> Pas de semantic layer. Chaque indicateur est une colonne d'un modèle `reporting`, déjà agrégée à la maille ; **pas de recalcul à partir des couches staging/marts** sauf question explicite sur le détail sous-jacent.

### Territoires et ruralité

- **Communes en programme Villages d'Avenir** → `fact_territoires_et_ruralite_dep.nb_communes_va`
- **Communes ACV** → `fact_territoires_et_ruralite_dep.nb_communes_acv`
- **Communes PVD** → `fact_territoires_et_ruralite_dep.nb_communes_pvd`

### Politique de la ville

- **Nombre de QPV** → `fact_politique_ville_dep.nb_qpv` (idem `_reg`/`_nat`)
- **Population en QPV** → `fact_politique_ville_dep.pop_municipale_qpv`

### Numérique

- **Projets FTHD** → `fact_numerique_dep.nb_projets_fthd`
- **Locaux raccordables FTTH** → `fact_numerique_dep.nb_locaux_raccordables_ftth`

### Dénominateurs (ratios)

- **Population du territoire** → `fact_contexte_territorial_<maille>.nb_habitants`
- **Nombre de communes du territoire** → `fact_contexte_territorial_<maille>.nb_communes`

> Cette liste n'est pas exhaustive — voir `anct/models/reporting/*/schema.yml` dans `repos/dbt-anct/` pour la liste complète des colonnes/indicateurs par domaine.

## Date filtering

> TODO : à valider avec l'utilisateur — convention de début de semaine (lundi/dimanche) et inclusion ou non de la période en cours. Les tables `reporting` semblent être des snapshots (pas de colonne de date par ligne visible dans les schémas inspectés) : `dim_derniere_actualisation_fiche` donne la date de dernière actualisation par modèle de fiche plutôt qu'un axe temporel filtrable. À confirmer une fois `nao sync` exécuté et les colonnes réelles disponibles.

## Analysis Process

### 1. Comprendre la question

- Identifier le programme/domaine concerné (voir `docs/anct.md`), la maille (commune/département/région/national) et les filtres.

### 2. Résoudre la définition de l'indicateur

- Pas de semantic layer → chercher d'abord dans `## Key Metrics Reference` ci-dessus.
- Sinon, chercher la colonne dans `anct/models/reporting/*/schema.yml` (`repos/dbt-anct/`).
- Sinon, formuler la définition envisagée et **la valider avec l'utilisateur** avant de requêter.

### 3. Lire la documentation pertinente

- `docs/anct.md` pour le contexte programme, `docs/architecture.md` pour le pipeline, avant de choisir une table.

### 4. Choisir la/les bonne(s) table(s)

- Question sur un programme → table `fact_<domaine>_<maille>` correspondante (voir Most Used Tables).
- Question nécessitant un ratio (ex. "% de communes en QPV") → joindre avec `fact_contexte_territorial_<maille>` pour le dénominateur.
- Question sur la fraîcheur des données affichées → `dim_derniere_actualisation_fiche`.

### 5. Vérifier les valeurs avant de filtrer

- Si `profiling.md` existe pour la table (activé dans `nao_config.yaml`), le lire avant tout filtre sur une valeur de colonne — ne jamais deviner un code INSEE ou un libellé.

### 6. Écrire des requêtes efficaces

- Toujours filtrer par `insee_dep`/`insee_reg`/`insee_com` selon la maille de la table ; noms qualifiés ; CTE pour les jointures avec `contexte_territorial`.

### 7. Valider les résultats

- Vérifier les NULLs sur les colonnes clés ; un total région doit être cohérent avec la somme de ses départements.

### 8. Donner du contexte

- Rattacher le chiffre au programme concerné et, si pertinent, à la maille de comparaison (dép/rég/national).

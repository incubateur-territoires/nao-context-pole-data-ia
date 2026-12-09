# ANCT — Agence Nationale de la Cohésion des Territoires

L'ANCT accompagne les collectivités locales (communes, EPCI, départements,
régions) et l'État déconcentré (préfectures) dans la mise en œuvre de
programmes nationaux d'aménagement du territoire.

Ce projet nao sert l'agent du **pôle data / IA** de l'ANCT : répondre à des
questions sur les données de reporting des programmes, à partir du datalake
PostgreSQL (schéma `dbt_reporting`) alimenté par le projet dbt.

## Programmes couverts (domaines des modèles dbt marts)

- **territoires_et_ruralite**
  - `acv` — Action Cœur de Ville
  - `pvd` — Petites Villes de Demain
  - `ruralite` (dont `villages_avenir`)
  - `crte` — Contrats de Relance et de Transition Écologique
  - `france_services`
  - `territoires_industrie`
- **politique_de_la_ville**
  - `qpv` — Quartiers Prioritaires de la Ville
  - `education_petite_enfance`
  - `emploi_formation_deveco`
- **numerique**
  - `fthd` — France Très Haut Débit
  - `inclusion_numerique`
  - `france_mobile`
  - `administration_plus`
  - `deveco`
  - `incubateur`
  - `nlnl` (Nouveau Lieu / Nouveau Lien)
- **aos** (Appui aux Opérateurs / Stratégies)
  - `reconquete_commerciale`
  - `pao`
  - `fabriques_prospectives`
  - `territoires_engagement`

Chaque programme a ses propres référentiels de suivi (bénéficiaires,
subventions, chefs de projet, indicateurs de contractualisation) qui
remontent dans le datalake puis sont transformés par dbt.

## Référentiels transverses

- **COG** (Code Officiel Géographique) et **intercommunalité** : base de
  toute jointure territoriale (commune → EPCI → département → région).
  Modèles sous `staging/referentiel` et `marts/referentiel`.
- Convention commune à tout le projet : un indicateur qui liste des
  **communes INSEE** utilise le suffixe `_commune` (structure standard
  `insee_com`/`lib_com`/`insee_dep`/`lib_dep`/`insee_reg`/`lib_reg`) ; un
  indicateur qui liste des entités libres (projets, territoires nommés)
  utilise `_liste`.

## Consommateurs des données de reporting

Le schéma `dbt_reporting` alimente notamment le **générateur de fiches
territoriales** (fiches.incubateur.anct.gouv.fr, connexion PostgreSQL
directe), utilisé par les collectivités et les préfectures pour consulter
des indicateurs par maille — région, département, national, **et aussi**
commune et EPCI, qui passent par ce même datalake (pas par Grist ; ces
mailles restent désactivées côté sélection dans l'interface pour une raison
indépendante). `dbt_reporting` alimente également Superset (BI interne).
PostgREST expose aussi ce schéma en API REST mais n'est consommé par aucun
de ces usages.

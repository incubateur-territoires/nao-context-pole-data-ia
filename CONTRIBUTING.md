# Contribuer à nao-context-pole-data-ia

Merci de votre intérêt pour ce projet ! Ce document vous guidera dans le processus de contribution.

Ce dépôt n'est pas une application classique mais un **contexte [nao](https://docs.getnao.io)** : il décrit à l'agent data du pôle data/IA comment interroger le datalake ANCT (schéma `dbt_reporting`).

## Signaler un problème

Pour les **bugs et suggestions d'améliorations** (règle incorrecte, métrique manquante, requête erronée), ouvrez une issue sur le dépôt.

Pour les **questions de sécurité** ou les sujets sensibles, contactez-nous directement à [donnees@incubateur.anct.gouv.fr](mailto:donnees@incubateur.anct.gouv.fr).

## Soumettre des modifications

1. Créez une branche à partir de `main`
2. Nommez votre branche de manière descriptive (ex: `ajout-regle-fthd`, `fix-metrique-pict`)
3. Modifiez `RULES.md` et/ou les fichiers sous `tests/`, `docs/`, `semantics/`
4. Assurez-vous que `nao sync` et `nao test` passent
5. Soumettez une pull request vers `main`

## Philosophie du code

### Simplicité avant tout

Les règles doivent rester lisibles et directes. Une règle ambiguë ou trop générale nuit à la fiabilité de l'agent plus qu'elle ne l'aide.

### Les tests font foi

Toute règle ou métrique ajoutée à `RULES.md` doit être accompagnée d'un test dans `tests/` (paire prompt → SQL attendu, voir `tests/test_example.yml`). C'est le seul moyen honnête de vérifier que le contexte fonctionne.

## Vérifier et tester

```bash
# vérifier la connectivité base + LLM
nao debug

# synchroniser les métadonnées et cloner les dépôts de contexte
nao sync

# exécuter la suite de tests
nao test

# interroger l'agent en local
nao chat
```

## Workflow des pull requests

### Avant de soumettre

- [ ] `nao sync` passe sans erreur
- [ ] `nao test` passe sans nouvelle régression
- [ ] Toute nouvelle règle/métrique a un test associé
- [ ] La branche est à jour avec `main`

### Revue de code

Chaque pull request sera revue par un membre de l'équipe. Soyez patient et ouvert aux suggestions. La revue de code est une opportunité d'apprentissage mutuel.

## Environnement de développement

Consultez le [README](README.md) pour le périmètre du contexte et les variables d'environnement requises (`DATALAKE_DB_*`, `MISTRAL_API_KEY`).

## Questions ?

N'hésitez pas à ouvrir une issue pour toute question. Nous sommes là pour vous aider !

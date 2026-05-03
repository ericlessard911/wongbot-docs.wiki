# Conflict Loader

## Fonctionnalite

Le module charge les paramètres du résolveur de conflits (structure_conflict_resolver) depuis la base de données (table module_tuning). Il joue un rôle clé dans la chaîne confluence en fournissant les configurations nécessaires aux résolveurs de conflits. Invoqué par confluence_engine pour initialiser les paramètres, par playbook_engine pour les règles de conflit, et en mode standalone pour les tests. Il gère les cas de conflit entre signaux via des seuils, pondérations temporelles et règles de priorité.

## Aspects techniques

- Type de module : loader
- Inputs : données de la base de données (module_tuning), valeurs par défaut hardcodées
- Outputs : dictionnaire de configuration (ConflictConfig), poids temporels (TFWeights)
- Logique principale : 
  1. Vérification du cache TTL
  2. Requête SQL vers module_tuning
  3. Fusion des paramètres DB avec les defaults
  4. Gestion des erreurs JSON/DB
- Dependances internes : tools.db_helper, confluence.conflict_resolvers.structure_conflict_resolver
- Paramètres de tuning :
  - min_delta_to_decide
  - min_abs_score
  - max_age_bars
  - htf_weight
  - mtf_weight
  - ltf_weight
  - use_breaker_tiebreak
  - breaker_bonus
  - allow_continuation_penalty
  - htf_set
  - mtf_set
  - ltf_set
  - freshness_override_threshold_sec
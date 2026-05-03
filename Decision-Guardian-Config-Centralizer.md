# Guardian Config Centralizer

## Fonctionnalite
Ce module centralise tous les paramètres de configuration pour le système de gardien (guardian) dans une table de base de données. Il évite les valeurs hardcoded en codant toutes les règles, seuils et ratios dans un seul endroit. Il est invoqué lors de l'initialisation du bot pour créer la table et insérer les valeurs par défaut, puis fournit une méthode pour récupérer tous les paramètres en une seule requête.

## Aspects techniques
- Type de module : Orchestrator
- Inputs : Nom de configuration (par défaut 'default')
- Outputs : Dictionnaire contenant tous les paramètres de configuration
- Logique principale :
  - Création/maj de la table guardian_config_extended avec toutes les sections de paramètres
  - Insertion des valeurs par défaut si la configuration n'existe pas
  - Récupération de tous les paramètres via une requête SQL
- Dependances internes : sqlalchemy, utils.db_engine, utils.logger
- Parametres de tuning :
  - cooldown_threshold_candles
  - cooldown_penalty_* (par intervalle de temps)
  - min_sentinel_confidence, min_confluence_score, min_decision_confidence
  - min_risk_reward_ratio, min_position_size_pct, max_position_size_pct
  - metacluster_confidence_boost, neural_learning_rate, etc.
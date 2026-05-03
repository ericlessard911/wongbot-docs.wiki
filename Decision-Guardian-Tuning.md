# Guardian Tuning

## Fonctionnalité
Module autonome pour générer des suggestions de tuning basées sur les événements d'apprentissage du Guardian. Il analyse historiquement les données pour ajuster des paramètres clés en fonction des codes de raison (reason_code). Ce module est invoqué périodiquement en mode batch pour améliorer les performances du Guardian via des ajustements paramétriques intelligents.

## Aspects techniques
- Type de module : Engine
- Inputs : Données historiques depuis bot_trading.guardian_learning_events
- Outputs : Suggestions de tuning (module, paramètre, delta, statistiques)
- Logique principale : 
  1. Requête SQL pour regrouper les événements par (module, reason_code)
  2. Calcul statistique (taux de downgrade, taux de gain)
  3. Application des règles heuristiques de REASON_TUNING_MAP
  4. Insertion des suggestions dans module_tuning_suggestions
- Dépendances : sqlalchemy, logger, db_engine
- Paramètres de tuning : lookback_days (30), min_samples (25), commit (True)
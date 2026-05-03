# Cache Stats Logger

## Fonctionnalite
Module d'audit des performances des singletons (CachedCostModel, CachedStateProvider, StatefulBrokerRoutingPolicy) appelé toutes les 50 décisions finalisées. Recueille des métriques de cache et produit des logs structurés pour surveiller l'efficacité du système. Intégré dans la pipeline de décision pour l'observabilité.

## Aspects techniques
- Type: helper
- Inputs: cost_model, state_provider, routing_policy, decision_count
- Outputs: logs structurés dans le système de logging
- Logique principale:
  1. Incrémente un compteur global
  2. Vérifie si le seuil de log (50) est atteint
  3. Exécute log_cache_stats() avec les singletons
  4. Loggue des métriques de cache (taille, TTL, taux de hit)
- Dependances internes: logging, threading
- Parametres de tuning:
  - log_threshold (50 par défaut)
  - _finalized_decision_count (compteur global)
  - _count_lock (lock pour thread safety)
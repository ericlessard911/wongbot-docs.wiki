# Task Scheduler

## Fonctionnalite
Orchestrateur de tâches DB-driven gérant l'exécution de workflows multi-broker. Il valide les conditions d'exécution (marché ouvert, dépendances), gère les états de tâches (pending/running/completed) et détecte les tâches zombies (stale running). Ce module est invoqué par le runner externe pour marquer les tâches en cours et gérer leurs transitions d'états.

## Aspects techniques
- Type: orchestrator
- Inputs: données de task_schedule depuis la DB
- Outputs: statuts mis à jour (completed/failed/blocked), reason_codes, métriques de santé
- Logique principale:
  1. Récupère les tâches en attente via SQL
  2. Vérifie marché ouvert et dépendances
  3. Gère les tâches bloquées/stale via des règles de timeout
  4. Met à jour les états via des requêtes SQL
- Dependances internes: sqlalchemy, utils.logger, bot_trading.task_schedule
- Paramètres de tuning:
  - DEFAULT_STALE_RUNNING_MIN (20 min)
  - DEFAULT_DEPENDENCY_FRESHNESS_MIN (30 min)
  - FREQUENCY_INTERVALS (every_5min, etc.)
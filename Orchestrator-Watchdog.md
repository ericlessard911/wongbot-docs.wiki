# Watchdog

## Fonctionnalite
Le module orchestrator_watchdog surveille l'exécution du pipeline de trading (core + finalize), gère les timeout, écrit des heartbeats dans la DB ou un fallback local, et assure un failover propre en cas de crash. Il est invoqué par le DecisionEngine V8.4 pour garantir la sécurité du cycle de trading.

## Aspects techniques
- Type de module : orchestrator
- Inputs : engine, symbol, timeframe, pipeline_fn
- Outputs : résultat du pipeline ou paquet failover structuré
- Logique principale :
  - Écrit un heartbeat SQL ou local toutes les 5s
  - Déclenche un timeout après 45s d'inactivité
  - Exécute le pipeline_fn(symbol, timeframe)
  - Gère les erreurs avec des paquets failover structurés
- Dependances internes : sqlalchemy, logger
- Parametres de tuning : heartbeat_interval=5s, max_cycle_duration=45s
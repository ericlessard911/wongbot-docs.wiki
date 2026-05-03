# Sentinel Orchestrator Bridge

## Fonctionnalite

Module de pont entre 6 moteurs de flux (momentum, structure, volume, breaker, imbalance, order flow) et le SentinelOrchestrator existant. Aggrege les signaux des moteurs via un consensus voting pour fournir une interface unifiée. Invoqué par le DecisionEngine pour analyser les symboles avec multi-engine analysis.

## Aspects techniques

- Type de module : orchestrator
- Inputs : symboles, données temporelles (pd.DataFrame)
- Outputs : signal unifié (LONG/SHORT/NEUTRAL), confiance, votes par moteur
- Logique principale :
  1. Charger 6 moteurs de flux
  2. Pour chaque symbole, analyser avec tous les moteurs
  3. Calculer consensus via voting pondéré
  4. Register l'interface unifiée avec SentinelOrchestratorV2
- Dependances internes : utils.logger, pandas, importlib
- Parametres de tuning : non specifie
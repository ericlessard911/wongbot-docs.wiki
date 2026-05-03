# Adaptive Tuner

## Fonctionnalite
Le module `adaptive_tuner` ajuste les paramètres des modules de trading adaptatifs (ex: sentinels, engines) en fonction des résultats des trades. Il est invoqué après la fermeture d'un trade dans `executor.py` pour optimiser les performances et les poids des modules via un filtre EMA (Exponential Moving Average).

## Aspects techniques
- Type : orchestrator
- Inputs : decision_id, pnl_usd, engines configurations
- Outputs : mise à jour des paramètres des modules (last_perf, weight, score_history)
- Logique principale : 
  1. Charge les engines liés à la décision
  2. Mappe les engines vers les modules adaptatifs
  3. Met à jour les performances via EMA et ajuste les poids
  4. Persiste les changements dans `module_tuning`
- Dependances : SQLAlchemy, module_tuning, sentinels_tracking
- Paramètres de tuning : EMA_ALPHA=0.20, WEIGHT_BOOST=1.05, HIGH_PERF=0.60, LOW_PERF=0.40, MAX_WEIGHT=0.30, MIN_WEIGHT=0.03, MAX_HISTORY=50
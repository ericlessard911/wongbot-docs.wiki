# Sniper Timeframe Mapping

## Fonctionnalite

Ce module mappe les timeframes de signal vers des timeframes de sniper (plus petites) pour créer des décisions au bon niveau. Il résout les collisions de timeframes entre signaux différents (ex: 1h + 30m → 15m + 5m). Appelé par orchestrator_core.py pour définir le timeframe de décision dans FinalDecision.

## Aspects techniques

- Type: orchestrator
- Inputs: timeframe de signal (str)
- Outputs: timeframe de sniper (str)
- Logique principale:
  - Recherche dans SNIPER_TIMEFRAME_MAP
  - Vérifie l'ordre hiérarchique des timeframes
  - Analyse les collisions entre signaux
- Dependances internes: SNIPER_TIMEFRAME_MAP, tf_order
- Parametres de tuning: AUCUN (pas de _DEFAULT_PARAMS ni params.get())
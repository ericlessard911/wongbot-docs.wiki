# Po3 Context

## Fonctionnalite

Le module Po3 Context analyse les mouvements de prix via l'algorithme PO3 (Price Objectivity 3) pour identifier la tendance dominante (bullish/bearish) et la phase du marché (accumulation/manipulation/complete). Il intègre des données de sentinels comme fallback quand la détection locale des sweeps échoue. Ce module fournit un contexte quantitatif pour les playbooks, appelé par confluence_engine (pour les signaux) et playbook_engine (pour les décisions), et peut s'exécuter en standalone pour des tests locaux.

## Aspects techniques

- Type de module : context-builder
- Inputs : symbol, timeframe, données des sentinels, résultats PO3
- Outputs : {confidence, bias, reason_codes, debug, bucket} (format compatible avec _normalize_to_module_result())
- Logique principale :
  1. Fetch des données OHLCV
  2. Détecte les phases PO3 et la tendance
  3. Intègre les sweeps de sentinels comme fallback
  4. Calcule la confiance et les codes raisons
- Dependances internes : confluence.po3_core, utils.logger, utils.db_engine
- Paramètres de tuning :
  - max_age_minutes (240 par défaut) dans _fetch_sentinel_sweeps
  - limit (260 par défaut) dans _fetch_candles
  - tf_weight (priorité aux cadres temporels) dans _fetch_sentinel_sweeps
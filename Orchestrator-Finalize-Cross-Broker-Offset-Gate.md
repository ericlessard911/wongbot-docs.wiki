# Finalize — Cross Broker Offset Gate

## Fonctionnalite
Le module gère les risques d'offset inter-brokers pour les trades forex/métal. Il rejette les trades basés sur des règles (timeframe 5m, sl trop serré, jour de semaine) et tente de dilater le SL si viable. Invoqué dans la pipeline de finalisation avant les gates de risque.

## Aspects techniques
- Type: gate
- Inputs: core_packet (symbol, timeframe, market_type, entry, sl, tp)
- Outputs: None (passé) ou dict de rejet
- Logique: Vérifie 4 règles de rejet, tente de dilater SL si non-hard-reject, enregistre audit trail
- Dependances: utils.logger, sl_resolver, sl_audit
- Paramètres: _PAIR_MIN_SL_DIST_PCT, _SUNDAY_MIN_SL_DIST_PCT, _MIN_VIABLE_RR_POST_WIDEN
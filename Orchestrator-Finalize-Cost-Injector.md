# Finalize — Cost Injector

## Fonctionnalite
Le module `cost_injector` injecte les coûts de courtage (spreads, commissions, glissements) dans le `core_packet` avant le calcul de la drag cost. Il corrige les distances SL trop serrées sur les crypto pour éviter les rejets systématiques (RR_NET_BELOW_FLOOR). Ce module relie le routing_broker_fees aux champs de coût du packet, assurant une estimation réaliste des coûts en pips.

## Aspects techniques
- Type de module: orchestrator
- Inputs: `core_packet` (dictionnaire contenant symbol, timeframe, market_type, entry_price), connexion DB
- Outputs: `core_packet` modifié avec `cost_total_pips`, `cost_spread_pips`, `cost_commission_pips`, `cost_slippement_est_pips`, `pip_value`, `cost_data_source`
- Logique principale:
  1. Enforce min SL distance pour crypto (widen SL/TP proportionnellement)
  2. Résolve le broker par market_type
  3. Fetch fees depuis routing_broker_fees (ou fallback si absent)
  4. Convertit les frais en pips via `_fees_to_pips`
  5. Injecte les champs de coût dans le core_packet
- Dependances internes: `sl_resolver`, `sl_audit`, `breakeven_manager`
- Parametres de tuning:
  - `_MIN_SL_DISTANCE_PCT_CRYPTO` (seuil minimal SL pour crypto par timeframe)
  - `_FALLBACK_FEES` (frais de secours pour asset_class non trouvés en DB)
  - `pip_value` (calculé via `_infer_pip_value` selon symbol/asset_class)

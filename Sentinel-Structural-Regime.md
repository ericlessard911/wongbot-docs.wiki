# Structural Regime

## Fonctionnalite

Ce sentinel détecte le régime structurel (BULLISH/BEARISH/NEUTRAL) d'un actif en analysant les sentinels HTF (High Timeframe) précalculés. Il identifie la phase ICT (Structure/Liquidity/Accum/Trap/Expansion) via l'aggrégation des verdicts de sentinels comme BOS, CHoCH, MSS, market_structure, distribution, accumulation, breaker et order_flow. Les conditions de déclenchement sont basées sur le régime détecté par `compute_htf_structural_regime` : BULLISH → bullish, BEARISH → bearish, NEUTRAL → neutral, et UNKNOWN → neutral avec status="no_signal" (HTF silencieux).

## Aspects techniques

- Type de sentinel : structurel
- Inputs : données HTF précalculées (sentinels BOS/CHoCH/MSS/market_structure/distribution/accumulation/breaker/order_flow), levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (phase, regime, dominant_tf, bull_total, bear_total, qualifying_events, tf_breakdown)
- Logique principale : 1. Charger les sentinels HTF via `load_sentinels_for_regime` 2. Calculer le régime via `compute_htf_structural_regime` 3. Mapper le régime détecté vers la direction finale (bullish/bearish/neutral)
- Dependances internes : structure.htf_structural_regime, utils.db_engine, market_filter
- Parametres de tuning : `DEFAULT_LOOKBACK_MINUTES` (1440 min)
- Timeframes supportés : tous les TFs via le filtre HTF dans `load_sentinels_for_regime`
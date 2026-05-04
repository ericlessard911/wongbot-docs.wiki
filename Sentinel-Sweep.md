# Sweep

## Fonctionnalite

Le SweepSentinel detecte les evenements de sweep de liquidite (institutionnel) ouvrant des opportunités de trade. Il observe les structures de prix (swing highs/lows) pour identifier des ruptures de zones de support/résistance suivies de reverses. Ce sentinel ne genere pas de signal directionnel, mais fournit des faits sur la force et le contexte du sweep.

Phase ICT: Structure (detection de patterns) / Accumulation (sweep bas) / Trap (sweep haut). Le declencheur est un wick au-delà d'un swing pivot confirmé, suivi d'une fermeture en sens inverse. Bullish quand le prix reprend après un sweep bas (SELL_SIDE), bearish quand il reprend après un sweep haut (BUY_SIDE).

## Aspects techniques

- Type: structurel (analyse de patterns de prix)
- Inputs: candles, levels DB, htf_bias, autres sentinels
- Outputs: direction (bullish/bearish/neutral), confiance (0-1), meta keys (wick_low, wick_high, rsi_slope)
- Logique principale: detection de swing pivots -> verification de wick -> calcul de force (ATR ratio) -> attribution de phase (accumulation/trap)
- Dependances internes: levels DB, market_filter, SentinelWeightingAdapter
- Parametres de tuning: lookback_period, atr_period, rsi_period, signature_min_score (dans _DEFAULT_PARAMS et params.get())
- Timeframes supportes: aucun filter explicite dans le code
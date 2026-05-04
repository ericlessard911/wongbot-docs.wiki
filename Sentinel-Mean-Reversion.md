# Mean Reversion

## Fonctionnalite

Le sentinel Mean Reversion détecte les structures de réversion statistique (prix éloigné de la moyenne mobile, RSI extrême) avec confirmation de volume et de bougie de rejet. Il s'applique à forex et crypto. Les phases ICT associées : EXPANSION (réversion forte), ACCUMULATION (réversion faible bullish), DISTRIBUTION (réversion bearish), et NEUTRAL (aucun signal). Le bullish est déclenché quand RSI < rsi_buy_opt et Z-score < -std_factor, le bearish quand RSI > rsi_sell_opt et Z-score > std_factor. Neutral en cas de conditions insuffisantes.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique principale : calcul RSI, Z-score, volume climax, ADX. Si RSI extrême + volume climax + ADX < threshold → signal. Confiance pondérée par RSI, Z-score, volume. Phase déterminée par confiance et transition_state.
- Dependances internes : SentinelWeightingAdapter, market_filter, DB params
- Parametres de tuning : lookback, std_factor, rsi_period, adx_threshold, vol_climax_factor, atr_mult, rsi_sell_opt, rsi_buy_opt, rsi_sweet_width, w_rsi, w_z, w_vol, w_sweet, min_confidence, candle_limit, vol_ma_period, expansion_confidence_threshold
- Timeframes supportes : tous (filter explicit dans le code)
# Liquidity Pool

## Fonctionnalite
Le sentinel Liquidity Pool detecte les zones de liquidity (EQH/EQL, sessions, gaps) pour identifier des niveaux de trade potentiels. Il analyse les extremums historiques, les volumes, et les sessions de marché pour determiner la phase LIQUIDITY. Le signal directionnel (bullish/bearish) est declenche par la position du prix actuel par rapport aux pools actifs. Les conditions sont : bullish si le prix est en dessous d'un support, bearish si au-dessus d'une resistance, neutral sinon.

## Aspects techniques
- Type : structurel / directionnel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (phase, clusters, trap_risk)
- Logique principale : detection des pools -> scoring via fill_probability -> direction basée sur la position du prix actuel
- Dependances : levels DB tables, market_filter, sentinels de confluence
- Parametres : lookback=50, tolerance=0.0015, threshold_pct=0.5, decay_half_life=25
- Timeframes : support tous les TFs avec filter explicite dans le code
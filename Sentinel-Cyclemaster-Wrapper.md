# Cyclemaster Wrapper

## Fonctionnalite
Le Cyclemaster Wrapper détecte les phases de marché (Expansion, Accumulation, Structure) et émet des signaux directionnels (bullish/bearish/neutral) en combinant le phase du marché, la force de tendance, l'alignement HTF et le régime de volatilité. Les conditions de déclenchement sont : bullish pour Expansion, Accumulation (force >40%), ou HTF aligné >0.65 avec force >70%. Bearish pour Distribution ou Capitulation. Neutral par défaut.

## Aspects techniques
- Type de sentinel : structurel / directionnel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (timestamp, version)
- Logique principale : detection de phase -> scoring -> classification via WongBrain (bullish_strong, bearish_strong, bullish, bearish, neutral)
- Dependances internes : CycleMasterSentinel v4.9, levels DB, market_filter
- Parametres de tuning : _DEFAULT_PARAMS, params.get(), SYMBOL_TIMEFRAME, TREND_STRENGTH_THRESHOLD, HTF_ALIGNMENT_THRESHOLD
- Timeframes supportes : 15m (par défaut), avec filter explicite dans le code
# Adx

## Fonctionnalite

Le sentinel ADX détecte la force et la direction de la tendance en analysant l'ADX (Average Directional Index) et les indicateurs de force (+DI/-DI). Il opère en phase de STRUCTURE (expansion/accumulation) en fonction du seuil ADX. Bullish si +DI - -DI > di_spread_epsilon, bearish si -DI - +DI > di_spread_epsilon, neutral sinon. Il fournit un contexte pour les playbooks ICT comme counter_trend_ifvg ou bos_continuation.

## Aspects techniques

- Type: structurel
- Inputs: candles, levels DB, htf_bias, autres sentinels
- Outputs: direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique: calcul ADX -> scoring -> direction (spread DI + ADX seuils) -> ajustement fraîcheur tendance
- Dependances: market_filter, levels DB, autres sentinels
- Paramètres: adx_period, strong_trend_threshold, moderate_trend_threshold, di_spread_epsilon (dans _DEFAULT_PARAMS)
- Timeframes: filter explicite dans le code (5m, 1h, 4h)

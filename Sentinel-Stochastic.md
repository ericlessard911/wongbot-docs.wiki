# Stochastic

## Fonctionnalite

Le sentinel Stochastic détecte l'état de momentum d'un actif via l'oscillateur stochastique (%K, %D). Il classe la zone (OVERSOLD/OVERBOUGHT/extreme/NEUTRAL), l'état de momentum (CONTINUATION/ACCELERATION/SHIFT/NEUTRAL), l'état de pression (SELL_EXHAUSTION/BUY_PRESSURE/etc.) et l'état d'accélération (BUILDING/STABLE/FADING). 

Le sentinel identifie 4 phases canoniques : EXPANSION (SHIFT ou ACCELERATION avec direction claire), ACCUMULATION (CONTINUATION bullish en zone oversold), DISTRIBUTION (CONTINUATION bearish en zone overbought ou SHIFT bearish), et NEUTRAL (aucune direction claire). 

La direction est un indicateur local de pression momentum, pas un biais de trade final. Les conditions de déclenchement : 
- bullish : %K > overbought_threshold et accélération positive
- bearish : %K < oversold_threshold et accélération négative
- neutral : %K dans zone neutre ou sans accélération claire

## Aspects techniques

- Type de sentinel : structurel / directionnel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique principale : 
  1. Calcul de %K et %D sur window k_period
  2. Classification de la zone (oversold/overbought/extreme)
  3. Analyse de la pente et accélération de %K/%D
  4. Détection de crossover et confluence
  5. Calcul de confiance via scoring et weighting
- Dependances internes : levels DB tables, market_filter, SentinelWeightingAdapter
- Parametres de tuning : 
  k_period, d_period, oversold_threshold, overbought_threshold,
  extreme_oversold, extreme_overbought, slope_flat_threshold,
  acceleration_threshold, shift_cross_bonus, extreme_zone_bonus,
  alignment_bonus, signature_min_score
- Timeframes supportes : tous (filter explicit dans le code)
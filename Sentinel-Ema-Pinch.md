# Ema Pinch

## Fonctionnalite

Le sentinel EMA Pinch détecte la compression dynamique entre les moyennes mobiles EMA20 et EMA50 comme signal précurseur de breakout. Il se concentre sur la vitesse de compression (pente) et non sur la distance statique. Le signal est émis uniquement lorsqu'une compression active est détectée avec une vitesse suffisante. Ce sentinel est spécifique aux marchés cryptos et utilise une heuristique simple pour déterminer la phase du marché (accumulation/distribution). Les conditions de déclenchement bullish/bearish sont basées sur la position relative des EMA et leur vitesse de compression, mais la direction finale est toujours 'neutral' car la prédiction de la direction du breakout est considérée comme peu fiable (accuracy 32.6%).

## Aspects techniques

- Type de sentinel : structurel / directionnel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction='neutral', confiance 0-1, meta keys: phase, velocity, distance
- Logique principale : calcul EMA → mesure distance → vérification seuil de distance → calcul vitesse de compression → validation vitesse seuil → émission signal si conditions remplies
- Dependances internes : sentinels.mood_manager, levels DB tables, market_filter
- Parametres de tuning : ema_fast, ema_slow, max_distance_pct, min_distance_pct, slope_lookback, min_velocity_pct_per_candle, volume_threshold, min_emit_score
- Timeframes supportes : filter explicite pour crypto-only
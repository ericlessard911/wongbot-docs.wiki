# Range Compression

## Fonctionnalite

Le sentinel Range Compression détecte la compression de plage (squeeze) indiquant une consolidation avant un breakout institutionnel. C'est un modèle clé dans la méthodologie ICT/SMC. Il identifie trois phases principales : consolidation (structure), liquidité, accumulation, trap et expansion. Le signal bullish est déclenché lors d'une phase d'accumulation (prix proche du bas de la plage), bearish lors d'une phase de distribution (prix proche du haut de la plage), et neutral en cas de prix au milieu de la plage. Les conditions de déclenchement reposent sur le ratio de compression (plage actuelle < 70% de la plage historique), la durée de la compression (au moins 3 bougies), et la volatilité basse (ATR < 0.7).

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique principale : calcul des plages actuelle/historique → ratio de compression → vérification de la durée de la compression → évaluation de la volatilité → détermination de la phase de prix (accumulation/distribution/milieu)
- Dependances internes : VolatilityManager, sentinels de confluence, levels DB tables, market_filter
- Parametres de tuning : lookback_bars, baseline_bars, confirmation_bars, compression_ratio_threshold, atr_factor, breakout_ready_vol_threshold, accumulation_threshold, htf_enabled, htf_timeframe, min_score, mood_enabled, max_signals_per_period, mood_lookback_bars, cooldown_bars
- Timeframes supportes : filter explicite dans le code (HTF 4h)
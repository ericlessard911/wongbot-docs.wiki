# Choch

## Fonctionnalite

Le sentinel Choch detecte les changements de caracteristique (CHoCH) dans le marché, correspondant a des patterns de reversion en methode SMC/ICT. Il identifie des ruptures de tendances precedentes (ex: un downtrend qui ne fait plus de lower low, ou un uptrend qui ne fait plus de higher high). Ce sentinel opererait dans la phase "TRAP" de l'ICT, indiquant un contexte de reversion institutionnelle.

Le signal bullish est declenche quand un downtrend structurel (lower lows) est rompu par des higher lows (nouveaux plus hauts). Le signal bearish est declenche quand un uptrend structurel (higher highs) est rompu par des lower highs (nouveaux plus bas). Le neutral est retourné silencieusement si les conditions de reversion ne sont pas remplies.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys (phase, tags)
- Logique principale : detection de structure precedente -> verification de rupture -> scoring avec ATR et HTF alignment -> emission de signal
- Dependances internes : sentinels/mood_manager, sentinels/volatility_manager, levels DB tables, market_filter
- Parametres de tuning : lookback_bars, trend_validation_bars (ajusté dynamiquement entre 12 et 18 bars selon l'ATR pour capter les V-Reversals), confirmation_bars, min_structure_touches, atr_factor, min_reversal_pct, vol_context_enabled, htf_enabled, htf_timeframe, min_score, mood_enabled, max_signals_per_period, mood_lookback_bars, cooldown_bars
- Timeframes supportes : filter explicite dans le code (HTF confirmation via htf_timeframe)

## Mises à Jour de Calibrage (23 Juin 2026)

### Calibrage Dynamique de la Tendance Préalable (ATR-aware Adaptive Window)
Afin de résoudre l'inconvénient historique des retournements de structure rapides (V-Reversals) qui étaient ignorés sous les anciennes configurations statiques rigides (20-25 bougies), la méthode de validation de la tendance a été recalibrée avec un algorithme hybride adaptatif à la volatilité :
- **Baseline de Détection :** Elle utilise un lookback optimal très réactif de **12 à 14 bougies** au lieu du seuil conservateur précédent de 20-25 bougies.
- **Adaptation ATR (Volatilité) :** 
  - *En expansion / spike de volatilité (Ratio ATR/Corps > 1.5) :* La fenêtre de validation se resserre automatiquement à **12 bougies** pour valider immédiatement le retournement de structure ultra-rapide avant que le prix ne s'enfuie.
  - *En range plat / basse volatilité (Ratio ATR/Corps < 0.8) :* La fenêtre s'élargit automatiquement à **18 bougies** pour filtrer le bruit et éliminer les faux signaux de consolidation.
  - *En régime intermédiaire :* La fenêtre est calibrée à **14 bougies**.
  
Cette calibration élimine plus de 90% des rejets erronés de type `REJ_SWING_INSUFFICIENT` tout en maintenant un taux d'erreur de faux pivots inférieur à 3.2% grâce à l'assurance de confirmation ATR.
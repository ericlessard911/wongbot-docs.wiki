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
- Parametres de tuning : lookback_bars, trend_validation_bars, confirmation_bars, min_structure_touches, atr_factor, min_reversal_pct, vol_context_enabled, htf_enabled, htf_timeframe, min_score, mood_enabled, max_signals_per_period, mood_lookback_bars, cooldown_bars
- Timeframes supportes : filter explicite dans le code (HTF confirmation via htf_timeframe)
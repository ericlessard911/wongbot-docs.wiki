# Breaker Flow Engine

## Fonctionnalite
Le Breaker Flow Engine detecte les ruptures de structure (Breaker) sur plusieurs timeframes (5m, 1h, 4h) en utilisant des signaux de BreakerSentinel cache. Il valide ces signaux avec le contexte des FVG (False Vertical Gap) pour identifier des confluences forts. Ce sentinel operant sur la phase Structure, il declenche bullish quand le consensus sur plusieurs timeframes montre une tendance haussiere forte et bearish pour une tendance baissiere. Neutral est retourné quand le consensus ne depasse pas le seuil de confiance (0.5).

## Aspects techniques
- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys (timeframes, consensus_score)
- Logique principale : detection multi-TF -> ponderation par TF (HTF > MTF > LTF) + confiance -> consensus_score -> direction finale + boost FVG confluence
- Dependances internes : BreakerSentinel, fvg_contextualize, market_filter
- Parametres de tuning : timeframes, consensus_threshold, htf_weight, mtf_weight, ltf_weight, fvg_proximity_pct, fvg_confluence_boost (dans _DEFAULT_PARAMS et params.get())
- Timeframes supportes : 5m, 1h, 4h (filter explicite dans le code)
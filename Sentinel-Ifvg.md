# Ifvg

## Fonctionnalite

Le sentinel IFVG detecte les zones de support/résistance inversées (inverted fair value gaps) formées par un gap de valeur juste (FVG) qui a été comblé (filled) et ensuite rétesté. Il identifie des signaux directionnels (bullish/bearish/neutral) en analysant la phase structurelle d'un marché où un FVG initial a été traversé et rétesté comme une zone de résistance/support inversée.

Le signal est declencheur lorsqu'un FVG est comblé (price traverse completement le gap) et rétesté avec une rejet (wick dans la zone, close de l'autre côté). La direction est l'inverse de l'original FVG (bull FVG → bearish, bear FVG → bullish). La phase ICT est "STRUCTURE" car ces zones deviennent autoritaires après un comblement et un retest.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys (zone_low, zone_high, fvg_type, fill_bar, retest_bar)
- Logique principale : detection de FVG → recherche de fill (traversée complete) → retest avec rejet → scoring (wick_depth, volume, HTF alignment) → direction inverse de l'original FVG
- Dependances internes : structure.fvg.detect_fvg, levels DB tables, market_filter
- Parametres de tuning : lookback_bars, min_fill_pct, max_age_since_fill_bars, min_retest_confidence, min_retest_wick_pct, min_score, htf_enabled, htf_timeframe, mood_enabled, max_signals_per_period, mood_lookback_bars, cooldown_bars
- Timeframes supportes : filter explicite dans le code (HTF timeframe configurable)
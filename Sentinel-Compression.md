# Compression

## Fonctionnalite

CompressionSentinel v3.0 detecte le regime de volatilite (compression/expansion) en analysant le rapport ATR (Average True Range) et les pentes des hauteurs/low. Ce sentinel operatoire identifie les phases ICT/SMC : 

- "EXPANSION" : ATR_now > breakout_factor * ATR_past + breakout rapide (TR > breakout_factor * ATR)
- "ACCUMULATION" : ATR_now << ATR_past + pentes convergentes (slope_high - slope_low > threshold)

Le signal bullish est declenche quand la pente des lows depasse celle des highs, et bearish inversement. Le score composite combine 3 tiers (Sweep/SMC/Momentum) avec des boosts de 0.35, 0.45 et 0.60.

## Aspects techniques

- Type : structurel (contexte de volatilite)
- Inputs : candles OHLC, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1.5), meta keys (phase, tags)
- Logique principale : 
  1. Detection ATR ratio et pentes convergentes (compression)
  2. Verification breakout_factor pour expansion
  3. Composite tiers (Sweep/SMC/Momentum) avec scoring cascade
- Dependances : market_filter, sentinels DB, indicators_results cache
- Parametres de tuning : 
  - window (lookback)
  - tr_ratio_threshold
  - slope_threshold
  - breakout_factor
  - fakeout_ratio
  - tier1_score_boost (0.70)
  - tier2_score_boost (0.80)
  - tier3_quality_factor (0.95)
- Timeframes : supporte via filter explicit dans le code (1h, 4h, 1d)

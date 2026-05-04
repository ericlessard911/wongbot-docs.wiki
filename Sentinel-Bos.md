# Bos

## Fonctionnalite

Le sentinel BOS détecte les ruptures de structure (Break of Structure) dans le cadre de la méthode ICT/SMC. Il identifie des continuations de tendance en analysant les ruptures des swing highs/lows. Le BOS bullish signale une continuation d'une tendance haussière (prix brise un swing high), le BOS bearish une continuation d'une tendance baissière (prix brise un swing low). Ce sentinel opère en phase d'EXPANSION, correspondant à des patterns de continuation/momentum.

Les conditions de déclenchement sont :
- BULLISH : prix brise un swing high avec un seuil d'ATR (min_break_pct) et confirmation multi-candles
- BEARISH : prix brise un swing low avec un seuil d'ATR et confirmation multi-candles
- NEUTRAL : pas de rupture détectée ou conditions insuffisantes

## Aspects techniques

- Type : structurel (détecte des ruptures de structure)
- Inputs : candles OHLC, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (break_pct, swing_high, swing_low)
- Logique principale :
  1. Détecte les swing highs/lows via des fractals
  2. Calcule la force de rupture (break_pct) par rapport à l'ATR
  3. Vérifie la confirmation multi-candles (confirmation_bars)
  4. Intègre le contexte de volatilité (prefer_low_vol)
  5. Confirme avec le bias HTF (htf_timeframe)
- Dependances internes : volatility_manager, market_filter, sentinels.mood_manager
- Paramètres de tuning :
  - lookback_bars (20)
  - swing_period (5)
  - confirmation_bars (2)
  - atr_factor (0.5)
  - min_break_pct (0.1)
  - prefer_low_vol (False)
  - htf_timeframe (4h)
- Timeframes supportés : tous (HTF confirmation via htf_timeframe)
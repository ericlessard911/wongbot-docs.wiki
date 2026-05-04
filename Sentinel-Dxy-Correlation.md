# Dxy Correlation

## Fonctionnalite

Le sentinel Dxy Correlation detecte la correlation entre le DXY (indice de volatilite du dollar) et les paires de devises. Il operate en phase de Structure/Liquidity en identifiant les tendances de correlation (bullish/bearish) via des niveaux de structure et de session. Les conditions declencheuses sont:

- Bullish: DXY et la paire montent simultanement avec un angle de correlation > seuil
- Bearish: DXY et la paire descendent simultanement avec un angle de correlation > seuil
- Neutral: correlation invalide (temps expire, niveaux manquants, volatilite insuffisante)

## Aspects techniques

- Type de sentinel : correlation
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys (target_price, sweep_side)
- Logique principale : 
  1. Detection de sweeps directionnels sur DXY et la paire
  2. Verification de correlation valide (temps, volatilite, niveaux)
  3. Calcul de confiance via engine de confiance
- Dependances internes : LevelBuilder, ForexDataLoader, FVGDetector, IFVGDetector
- Parametres de tuning : 
  - tf_dxy, tf_pair, bars_dxy, bars_pair
  - swing_order, max_level_age_bars
  - min_atr_pct, min_atr_abs_pips
  - enforce_time_window
- Timeframes supportes : 5m, 15m, 1h (avec filter explicite dans le code)
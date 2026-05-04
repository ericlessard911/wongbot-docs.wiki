# Range Compression Context

## Fonctionnalité

Ce sentinel détecte les structures de compression de plage (range compression) et les valide via une chaîne de trigger (break de ligne de tendance) et de confirmation (déplacement institutionnel). Il suit la phase ICT : 

- **Structure** : identification de la plage compressée via des pivots et ratios de compression
- **Liquidity** : suivi des volumes et de la volatilité
- **Accum/Trap** : validation du break directionnel selon la phase (accumulation = bullish, distribution = bearish)
- **Expansion** : vérification du déplacement minimum (0.5%+)

Conditions de direction :
- **Bullish** : break haussier sur phase d'accumulation
- **Bearish** : break baissier sur phase de distribution
- **Neutral** : phase de milieu avec break dans n'importe quelle direction

## Aspects techniques

- **Type** : context manager (structurel + directionnel)
- **Inputs** : candles, levels DB, htf_bias, sentinels de setup/trade
- **Outputs** : {'direction': 'bullish/bearish/neutral', 'confidence': 0-1, 'setup_id', 'timeline'}
- **Logique principale** :
  1. Detection de la compression via ratios et pivots
  2. Validation du break directionnel selon phase
  3. Verification du déplacement institutionnel (>=0.5%)
- **Dependances** : sentinels de setup, DB range_compression_setups, market_filter
- **Paramètres** : setup_timeout_bars (50), trigger_validation_bars (2), confirmation_min_displacement_pct (0.5%)
- **Timeframes** : supporté via symbol+timeframe (ex: BTCUSDT_1H)

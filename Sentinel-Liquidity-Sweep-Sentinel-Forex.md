# Liquidity Sweep Sentinel Forex

## Fonctionnalité

Le sentinel Liquidity Sweep Forex détecte les événements de sweep de liquidité dans les marchés forex. Il identifie des phases de **liquidity** (Structure/Liquidity/Accum/Trap/Expansion) en analysant les ruptures de supports/résistances avec des volumes anormaux. Les conditions de déclenchement sont :

- **Bullish** : Prix brise en dessous du support, clôture au-dessus (volume_ratio ≥ 1.3, force de rejet ≥ 0.3)
- **Bearish** : Prix brise au-dessus de la résistance, clôture en dessous (même critères)
- **Neutral** : Aucun sweep détecté ou validation session/spread échouée

## Aspects techniques

- **Type** : Directionnel
- **Inputs** : candles, levels DB, htf_bias, autres sentinels
- **Outputs** : {'direction': 'bullish/bearish/neutral', 'confidence': 0-1, 'meta': {...}}
- **Logique principale** : 
  1. Détecte sweep via rupture de niveau + rejet + volume anormal
  2. Calcule force de rejet et risque de trap
  3. Valide session de trading (London/New York/Asia)
  4. Filtre spreads excessifs
- **Dépendances** : levels DB tables, market_filter, sentinels base
- **Paramètres de tuning** : 
  - `min_volume_ratio` (1.3)
  - `min_rejection_strength` (0.3)
  - `sweep_depth_min_pct` (0.5%)
  - `lookback_bars` (50)
  - `spread_tolerance_pips` (2.0)
- **Timeframes supportés** : 1w, 1d, 4h, 1h, 5m (via filter dynamique)
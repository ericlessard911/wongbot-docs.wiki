# Imbalance Flow Engine

## Fonctionnalite

Le sentinel Imbalance Flow Engine detecte les imbalances de liquidite (FVG/Order Block) dans la phase LIQUIDITY. Il identifie les zones de pression bid/ask asymmetriques via des gaps non remplis (FVG) et des blocs de volume (OB) avec confirmation de displacement. Les conditions declencheuses sont :

- Bullish : gap up (Low[i] > High[i-1]) avec taille >= fvg_threshold
- Bearish : gap down (High[i] < Low[i-1]) avec taille >= fvg_threshold
- Neutral : absence de gaps significatifs ou de volume spikes detectables

## Aspects techniques

- Type : directionnel / regime
- Inputs : candles, volume, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys (fvg_details, ob_details)
- Logique principale : detection de gaps -> scoring via volume_spike/displacement -> direction avec ponderation trap_risk
- Dependances internes : guardian_sentinel, htf_bias_manager, levels DB
- Parametres de tuning : fvg_threshold, volume_spike_threshold, displacement_threshold, min_imbalance_ratio
- Timeframes supportes : 5m,15m,1h,4h,1d (avec lookback dynamique)

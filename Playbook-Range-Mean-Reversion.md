# Range Mean Reversion

## Fonctionnalité

Ce playbook détecte des opportunités de reversion à la moyenne dans des zones de consolidation (range). Il cible des scénarios où le prix est proche d'une borne de range avec des signaux de rejet forts, en priorisant les structures de range de qualité. La philosophie d'entrée repose sur la validation de la rupture de la zone de congestion par des indicateurs techniques (RSI, Z-score) et la présence de signaux de rejet (candle de rejet).

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes requises : non spécifié
- Inputs : sentinel_results (résultats des sentinels), bias (biais HTF BTC), données de bougies
- Conditions d'entrée : prix proche de la borne basse (LONG) ou haute (SHORT) du range, RSI extrême, Z-score significatif, présence de candle de rejet
- Calcul SL/TP : SL au-delà de la borne du range + ATR buffer, TP1 à la moyenne du range (si activé), TP2 à l'autre borne du range - ATR buffer
- Paramètres : min_candles, lookback_range, min_touches_per_side, touch_tolerance_atr_mult, min_range_width_atr, max_range_width_atr, zscore_long_threshold, zscore_short_threshold, rsi_long_max, rsi_short_min, min_rejection_strength, sl_atr_buffer, tp1_at_midline, tp2_at_opposite_edge, min_rr, etc. (voir _DEFAULT_PARAMS)
# Judas Swing

## Fonctionnalité

Détecte le pattern *Judas Swing* (faux mouvement, réversal brusque, pullback). Cible les scénarios de marché où un faux mouvement est suivi d'une réversal net (BOS/CHOCH) et d'une correction (mitigation). La philosophie d'entrée est de confirmer le réversal + pullback pour entrer en direction opposée au faux mouvement.

## Aspects techniques

- Symboles supportés : EURUSD, USDJPY, GBPUSD, USDCAD, USDCHF, EURGBP, EURJPY, GBPJPY (non spécifié pour les autres)
- Timeframes requises : 5m
- Inputs : sentinel_results (displacement, bos/choch, mitigation), htf_bias, ctx (dxy_prices, atr_5m, doji_candle, next_candle, htf_obstacle)
- Conditions d'entrée : displacement > min_swing_size (%), réversal > min_reversal_pct (%), mitigation confirmée, doji validé par le prochain candle
- Calcul SL/TP : SL = max(6 pips, 0.3 * ATR_5m) ; TP clamped avant obstacle HTF si fourni, RR = (TP - entry) / (entry - SL)
- Paramètres : min_swing_size, min_reversal_pct, min_confidence, htf_boost, htf_clamp_max, base_confidence, dxy_penalty_unavailable, dxy_penalty_mismatch, max_correlation_window, atr_sl_k, sl_min_pips
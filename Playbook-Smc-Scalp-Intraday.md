# Smc Scalp Intraday

## Fonctionnalite

Ce playbook detecte des opportunités de scalping intraday sur des actifs forex/crypto. Il cible des scenarios de tendance courte (5-30 minutes) avec une philosophie d'entrée basée sur la fusion de confiance (logit), le ratio risque-récompense (RR) ajusté par la volatilité, et la cohérence des niveaux de prix (SL/TP). Le système privilégie les setups avec un RR minimal par timeframe et des conditions de volatilité compatibles.

## Aspects techniques

- Symboles supportés : non specifie
- Timeframes supportées : 5m, 15m, 30m
- Inputs : sentinel_results, bias, last_price, atr, volatility_regime, liq_pockets, nearest_ob
- Conditions d'entrée : timeframe autorisée, direction bullish/bearish, niveaux de prix valides (TP > SL > entry), RR >= seuil TF + penalité volatilité
- Calcul SL/TP : ATR * mult_SL/TP, avec override par les poches de liquidité structurales (liq_pockets) si RR >= struct_tp_min_rr
- Paramètres : allowed_timeframes, min_confidence, rr_min_by_tf, atr_sl_mult, atr_tp1_mult, atr_tp2_mult, fallback_sl_pct, vol_penalty, w_conf, w_rr, w_cost, w_regime, struct_boost, struct_penalty, struct_tp_min_rr
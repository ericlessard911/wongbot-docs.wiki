# Sweep Htf Bias

## Fonctionnalite

Ce playbook detecte les biases a haute frequence (HTF) et aligne les entrees en fonction des structures de marche (BOS/CHOCH), des zones de liquidity (OB/FVG) et des sessions de trade (Asia/London/NY). Il cible les scenarios de continuation dans les tendances et de reversal dans les ranges, en privilegiant les entrees alignees avec le bias HTF. La philosophie est de surf la vague en se positionnant dans les zones de liquidity ou de structure confirmee.

## Aspects techniques

- Symboles supportes : non specifie
- Timeframes supportees : 15m, 4H, daily
- Inputs : sentinel_results, bias, market_structure, liquidity_pockets, order_blocks, fvg_zones
- Conditions d'entree : structure BOS/CHOCH confirmee, OB/FVG mitigation, stop derriere la zone de sweep ou de liquidity
- Calcul SL/TP : SL = ATR * sl_atr_k + pip_floor, TP = entry +/- 3x ATR avec clamping sur obstacles HTF
- Parametres : min_confidence, rr_min, daily_range_consumed_pct, atr_target_min_ratio, discount_threshold, htf_boost, double_sweep_penalty, base_confidence, penetration_trap_threshold, ob_min_score, sessions horaires, candle_lookback, sl_atr_period, doji_body_ratio, htf_contradiction_clamp
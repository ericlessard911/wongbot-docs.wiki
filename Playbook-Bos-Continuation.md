# Bos Continuation

## Fonctionnalite
Ce playbook détecte des continuations de tendance après un BOS (Breakout Strength) confirmé, en ciblant des scénarios de pullback en mitigation. Il suit la vague en entrant en zone de retracement structurel (FVG/swing) plutôt que de courir après le breakout. Philosophie : risque plein 1.0x avec SL structurel (prev_swing), RR 1.0-3.0, en évitant le FOMO via des entrées discrètes en zone de mitigation.

## Aspects techniques
- Symboles supportés : FOREX, METALS, CRYPTO
- Timeframes : non spécifié
- Inputs : sentinel_results, bias, liquidity_context, ifvg, prev_swing_high/low, ATR
- Conditions d'entrée : BOS.dir == bias_dir (>=0.6), prix en zone de mitigation (ATR*2), contexte liquidité actif, pas de signaux conflictuels (IFVG opposé >=0.75)
- Calcul SL/TP : SL=prev_swing ± buffer (0.2%), TP=entry ± (SL_distance * 2.0), RR=TP/SL
- Paramètres : min_bos_quality=0.6, target_rr=2.0, min_rr=1.0, max_rr=3.0, position_size_factor=1.0, sl_buffer_pct=0.2%
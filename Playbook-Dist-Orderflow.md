# Dist Orderflow

## Fonctionnalite
Capte les signaux distribution + order_flow en phase STRUCTURE/EXPANSION. Cible les reversal bearish sur distribution institutionnelle détectée par le order flow. Symétrique à accum_orderflow mais inclut CRYPTO. 5m-30m setup → 15m/30m execution.

## Aspects techniques
- Symboles supportés : FOREX, METALS, CRYPTO
- Timeframes : setup (5m, 15m), execution (15m, 30m)
- Inputs : sentinel_results, bias, zone_health, current_price
- Conditions d'entrée : zone_proximity_max_pct ≤ 0.005, zh_bias_must_align=true, tds ≥ 0.98
- Calcul SL/TP : SL = zone_high * (1 + 0.003), TP = price - (SL_distance * 2.0)
- Paramètres : min_signal_confidence=0.55, min_engines_aligned=2, min_zh_strength=20, min_tds=0.98, max_zone_proximity_pct=0.005, target_rr=2.0, min_rr=1.5, sl_buffer_pct=0.003
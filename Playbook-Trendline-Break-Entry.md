# Trendline Break Entry

## Fonctionnalité
Ce playbook détecte les ruptures de lignes de tendance (trendline breaks) sur les marchés forex/crypto. Il cible les scénarios de continuation de tendance forte, en entrant soit sur un breakout confirmé (prix franchit la ligne de tendance avec displacement), soit sur un retest (prix revient tester la ligne brisée après un breakout). La philosophie est de trader la continuation de la tendance, en priorisant la validation multi-TF et le respect des ratios risque-récompense.

## Aspects techniques
- Symboles supportés : non spécifié
- Timeframes requises : toutes (dépendent des données disponibles)
- Inputs : sentinel_results (résultats des sentinels), htf_bias (biais HTF)
- Conditions d'entrée : rupture de ligne >12% + volume >120% + displacement valide (body ratio >55% + ATR expansion >90%)
- Calcul SL/TP : SL = ligne de tendance - buffer ATR (20%), TP = SL + RR*2.5 (RR >2x)
- Paramètres : min_sentinel_score, min_engine_confidence, min_rr, entry_mode (breakout/retest), retest_tolerance_atr, stop_buffer_atr, target_rr, retest_boost, volume_boost, engine_boost, r_squared_boost
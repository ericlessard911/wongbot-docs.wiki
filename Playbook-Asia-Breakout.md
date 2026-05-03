# Asia Breakout

## Fonctionnalite
Ce playbook détecte un breakout du range de consolidation asiatique (00:00-08:00 UTC) vers l'ouverture de Londres (08:00-11:00 UTC). Il cible le scénario de direction institutionnelle après la phase de consolidation asiatique. La philosophie d'entrée repose sur la cassure du range Asia confirmée par une extension de 5% du range, avec un ratio risque-récompense minimum de 2:1.

## Aspects techniques
- Symboles supportés : non spécifié
- Timeframes requises : 15m (candles)
- Inputs : sentinel_results (prix dernier, close), htf_bias (direction haute fréquence)
- Conditions d'entrée : prix cassant le Asia High (bullish) ou Asia Low (bearish) avec confirmation de 5% du range
- Calcul SL/TP : SL = Asia Low (bearish) ou Asia High (bullish), TP = entry + range * tp_mult (2.0x)
- Paramètres : min_rr (2.0), tp_mult (2.0), max_chase_pct (0.3%), min_range_pct (15%), min_confidence_base (58%), london_boost (5%), require_htf_alignment (bool), htf_dual_filter (bool), breakout_confirm_pct (5%), price_decimals (3), enabled (bool)
# Rsd

## Fonctionnalite

Le playbook RSD (Range -> Sweep -> Displacement) detecte des structures de prix caracterisees par une formation de range, suivie d'un sweep (mouvement vers une extremite) et d'une displacement (breakout). Il cible des scenarios de tendance forte ouverte par un mouvement de prix qui depasse un niveau clé. La philosophie d'entree repose sur la validation du RR theorique (minimum 2.0) et de la confiance cumulative (blending upstream + RSD calculation), en surfant la vague plutot que de la combattre.

## Aspects techniques

- Symboles supportes : non specifie
- Timeframes supportees : non specifie
- Inputs : sentinel_results, bias, entry_price, sl, tp1, swings_4h, htf_bias, current_price, confidence, upstream_confidence, sweep_bar_index, sweep_price, sweep_size_pct, range_bar_index, range_size_pct, disp_bar_index, disp_size_pct, events_count
- Conditions d'entree : RR theorique >= min_rr_theo (2.0), RR efficace >= min_rr_eff (1.5), absence de mouvement adverse, seuil de confiance blendee (0.60 upstream + 0.40 RSD)
- Calcul SL/TP : SL = extremum oppose de la range, TP1 = prix actuel + 2x distance au SL (pour long) ou -2x distance au SL (pour short)
- Parametres : min_rr_theo, min_rr_eff, adverse_sl_margin_pct, confidence_blend_weight, veto_can_deactivate
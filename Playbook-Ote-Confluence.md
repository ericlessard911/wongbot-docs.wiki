# Ote Confluence

## Fonctionnalite

Le playbook détecte des setups de confluence entre un sweep (mouvement de prix) et une déplacement (BOS/CHOCH) pour identifier des opportunités de trading. Il cible des scénarios où le prix se situe dans la zone OTE (zone de trading) avec une structure valide et une asymétrie de risque-récompense (RR) suffisante. La philosophie d'entrée repose sur la cohérence des signaux, la présence de direction de déplacement, et la validation par des couches de confiance multi-niveaux.

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes requises : non spécifié
- Inputs : sentinel_results (résultats des signaux), bias (tendance), contexte (prix, bar_index, événements)
- Conditions d'entrée : présence de sweep et déplacement, prix dans la zone OTE, direction de déplacement cohérente, RR >= min, bar_index > 0
- Calcul SL/TP : formule basée sur la position (long/short), SL au niveau de l'extreme du sweep, TP calculé pour maintenir le RR
- Paramètres : ote_min_pct, ote_max_pct, min_sweep_confidence, min_displacement_confidence, rr_min, sl_buffer_pct, price_tolerance_pct, confidence_mix, base_conf_floor, base_conf_ceil, rr_bonus_max, ote_center_bonus, ote_edge_penalty, ote_edge_band_pct, veto_can_deactivate, veto_soft_kill_below
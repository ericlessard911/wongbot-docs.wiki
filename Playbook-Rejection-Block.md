# Rejection Block

## Fonctionnalité
Ce playbook détecte les zones de rejet (rejection zones) sur les graphiques, ciblant les scénarios où le prix reteste un niveau clé après une rupture. Il vise à entrer en position lorsque le prix confirme un rejet fort, avec une confiance seuil et un ratio risque-récompense (RR) adéquat. La philosophie d'entrée repose sur la validation du rejet par un mouvement de prix clair, évitant les fausses ruptures.

## Aspects techniques
- Symboles supportés : non spécifié
- Timeframes requises : non spécifié
- Inputs : sentinel_results (contexte de rejet), htf_bias (orientation à plus long terme)
- Conditions d'entrée : retest de la zone de rejet, score de trap ≥ seuil, alignement avec le bias HTF
- Calcul SL/TP : SL = wick_tip - (ATR × 0.25), TP = entry + (risk × 2.5), RR = (TP - entry)/risk
- Paramètres : min_confidence, min_rr, target_rr, sl_buffer_atr_factor, entry_buffer_pct, max_retest_proximity_pct, primary_score_th, amplify_score_th, veto_score_th, veto_requires_retest
# Volatility Regime

## Fonctionnalite

Ce playbook détecte les transitions de régimes de volatilité (low → normal → high) et produit un paquet de contexte de risque utilisable par les modules de gestion de position. Il cible les scénarios de marché marqués par des ruptures structurelles (ex: bulles, corrections brutales) et privilégie les entrées lors de transitions rapides de volatilité confirmées par plusieurs barres.

## Aspects techniques

- Symboles supportés : FOREX/CRYPTO (non spécifié)
- Timeframes requises : toutes (non spécifié)
- Inputs : sentinel_results (métriques de volatilité), htf_bias (biais de haut TF)
- Conditions d'entrée : transition de régime validée (étape 1), confirmation de barres (étape 2), mouvement significatif (étape 3), alignement HTF (étape 4)
- Calcul SL/TP : non spécifié (formules dans le code principal)
- Paramètres : min_bars_confirmed, vol_ratio_significant_abs_delta, htf_bonus/penalty, base_confidence_default, vol_confidence_penalty_scale, params.get() (cf. _DEFAULT_PARAMS)
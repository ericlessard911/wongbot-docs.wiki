# Synthetic Structure

## Fonctionnalité

Ce playbook détecte les structures synthétiques (synthetic_from_ref_price) en analysant les zones de prix avec des critères de volatilité et de réaction. Il cible les scénarios de marche à forte probabilité en combinant la validation des zones de support/résistance avec un alignement de biais. La philosophie d'entrée repose sur un RR dynamique (risk-reward) ajusté en fonction de la confiance du signal, avec un seuil minimal de 1.5x et un maximum de 2.5x.

## Aspects techniques

- Symboles supportés : FOREX, METALS, CRYPTO
- Timeframes supportés : 4h, 1h, 30m, 15m, 5m
- Inputs : sentinel_results, bias, current_price, confidence
- Conditions d'entrée : alignement de biais, vérification du cooldown, validation de la zone SL via les zones FVG
- Calcul SL/TP : SL basé sur les zones FVG, TP calculé via RR dynamique (RR = BASE_RR + confidence * RR_SCALE, capé à MAX_RR)
- Paramètres : cooldown_window_minutes, max_trades_per_window, circuit_breaker_sl_count, sl_buffer_pct, max_sl_pct, min_sl_pct, min_rr, base_rr, rr_scale, max_rr, score_reaction_weight, score_touches_penalty, score_volatility_bonus
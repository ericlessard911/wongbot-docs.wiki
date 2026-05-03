# Session Window

## Fonctionnalité

Ce playbook détecte les sessions de marché actives (killzone, silver bullet, OTE) en se basant sur l'heure UTC. Il cible les scénarios de trading alignés avec les périodes de forte volatilité ou de tendance dominante. La philosophie d'entrée repose sur une corrélation entre le contexte horaire et les signaux sentinels, avec un seuil d'alignement minimal pour valider l'opportunité.

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes requises : non spécifié
- Inputs : sentinel_results, bias, htf_bias
- Conditions d'entrée : score d'alignement >= min_alignment_score, session active (killzone/silver/OTE)
- Calcul SL/TP : non spécifié
- Paramètres : market_type, killzone_start, killzone_end, silver_start, silver_end, ote_start, ote_end, crypto_multiplier, session_base_impact, min_alignment_score, outside_penalty
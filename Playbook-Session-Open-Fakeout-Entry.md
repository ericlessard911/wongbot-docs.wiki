# Session Open Fakeout Entry

## Fonctionnalité

Ce playbook détecte les reverses après un fakeout à l'ouverture de session (London 03:00 EST, NY 09:30 EST). Il cible des scénarios où le prix initialement se déplace dans une direction (fakeout), puis retrouve brutalement sa tendance inverse. La philosophie d'entrée repose sur l'identification de la bougie de réversal post-fakeout, en s'appuyant sur des niveaux structurels et des confirmations de tendance haute fréquence (HTF).

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes supportées : non spécifié
- Inputs : sentinel_results (résultats des signaux), htf_bias (biais haute fréquence)
- Conditions d'entrée : détection de fakeout à l'ouverture de session + confirmation de réversal via des bougies de clôture
- Calcul SL/TP : non spécifié
- Paramètres : fakeout_window_min, fakeout_min_pct, reversal_confirm_candles, min_rr, min_confidence, enabled
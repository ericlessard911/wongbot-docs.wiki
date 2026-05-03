# Trend Continuation

## Fonctionnalité

Ce playbook détecte la continuation de tendances marquées par un ADX HTF élevé, une confirmation de structure (BOS) et un volume soutenant la tendance. Il cible les scénarios de marche où la tendance se prolonge sans signes de faiblesse structurelle. La philosophie d'entrée repose sur la validation contextuelle : un ADX fort, une confirmation de structure et un volume en expansion sont requis pour autoriser l'entrée.

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes supportées : non spécifié
- Inputs : sentinel_results (ADX HTF, BOS, volatilité, volume), htf_bias (direction)
- Conditions d'entrée : ADX ≥ seuil agressif + BOS confirmé + volume trending + volatilité expanding + mood confiant → mode agressif ; ADX ≥ seuil min + BOS + volume → mode normal
- Calcul SL/TP : non spécifié
- Paramètres : block_guardian_moods, allowed_regimes, adx_min_block, adx_aggressive, degrade_if_no_bos, degrade_if_contracting_vol, factor_degrade_no_bos, factor_degrade_contracting, factor_degrade_uncertain, factor_allow_normal, factor_allow_aggressive, confidence_degrade, confidence_allow_normal, confidence_allow_aggressive
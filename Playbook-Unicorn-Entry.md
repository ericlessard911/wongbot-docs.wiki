# Unicorn Entry

## Fonctionnalité

Ce playbook détecte des patterns de continuation (sweep, displacement, FVG/imbalance, pullback) pour identifier des entrées en phase avec la tendance. Il cible des scénarios de marché en mouvement (surf the wave) plutôt que des revers. Sa philosophie d'entrée repose sur la confluence de signaux multiples (sweepflow, displacement, FVG, mitigation) avec un bias haute fréquence (HTF) pour valider la direction.

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes supportées : non spécifié
- Inputs : sentinel_results, bias (HTF), symbol, timeframe
- Conditions d'entrée : confluence de 3+ signaux (sweep, displacement, FVG, pullback) avec confiance > 0.5, alignement avec HTF, prix dans zone de FVG
- Calcul SL/TP : non spécifié
- Paramètres : non spécifié
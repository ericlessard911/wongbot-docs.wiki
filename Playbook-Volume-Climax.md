# Volume Climax

## Fonctionnalité

Ce playbook détecte les climaxes de volume (extremums de volume) dans les actifs financiers. Il cible les scénarios de réversal (retournement de tendance) après des niveaux de volume extrêmes, en vérifiant la durabilité, la magnitude et l'alignement avec le mouvement de prix. La philosophie d'entrée repose sur l'idée que les climaxes de volume signalent des points de saturation de la liquidité, ouvrant la voie à des reversals significatifs.

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes requises : non spécifié
- Inputs : sentinel_results, bias, metrics (volume_ratio, price_change_pct)
- Conditions d'entrée : 6 étapes (validité du climax, durabilité, magnitude, alignement prix/volume, confirmation HTF, gate de mood)
- Calcul SL/TP : non spécifié
- Paramètres : min_sustained, vol_ratio_significant, price_change_threshold, state_table
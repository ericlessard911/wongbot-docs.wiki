# Sweep Ob Choch

## Fonctionnalite

Ce playbook detecte les structures de trade "sweep -> OB -> CHoCh" sur les actifs forex/crypto. Il cible les scenarios de trend continuation ou de reversal, en privilegiant les structures ou l'OB precede ou coincide avec le sweep (ICT-pure). La philosophie d'entree repose sur la validation de la structure prix entre sweep et CHoCh, avec des seuils de confiance pour les elements constitutifs.

## Aspects techniques

- Symboles supportes : non specifie
- Timeframes supportees : non specifie
- Inputs : sentinel_results, bias, events (sweep, ob, choch)
- Conditions d'entree : sequence sweep -> ob (avant/apres) -> choch avec validation de direction et prix
- Calcul SL/TP : buffer_pct_of_range (20%) sur la fourchette, sl_floor_price (1e-9), risk_floor (1e-12)
- Parametres : enabled, mode (soft/strict), max_bars_sweep_to_ob_before, max_bars_sweep_to_ob_after, min_ob_score (0.60), min_confidence_confirmed (0.75), timestamp_audit_policy (warn/block/ignore), require_structure_prices
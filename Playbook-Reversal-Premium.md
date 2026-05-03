# Reversal Premium

## Fonctionnalité

Ce playbook détecte des structures de réversal à des niveaux premium (short) ou discount (long) après une zone de supply/demand. Il cible des scénarios de rupture de zones clés avec confirmation de momentum (MSS/BOS) et validation de sweep/rejection. La philosophie d'entrée repose sur la confluence de signaux contextuels (fresh zone, in_zone) et l'alignement avec le bias HTF, avec un calcul de SL/TP basé sur le prix de la zone et le ATR.

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes supportées : non spécifié
- Inputs : sentinel_results (ReversalPremiumSentinel), htf_bias, last_price, atr
- Conditions d'entrée : score_sentinel >= 0.55, alignement HTF, flags MSS/BOS/fresh_zone/in_zone/swept
- Calcul SL/TP : SL = zone_price ± sl_atr_factor * ATR ; TP = entry ± RR * risque
- Paramètres : min_sentinel_score, min_confidence, target_rr, sl_atr_factor, entry_offset_pct
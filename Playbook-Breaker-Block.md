# Breaker Block

## Fonctionnalité
Le playbook détecte les *breaker blocks* (échecs de rupture de niveaux de swing), où le prix franchit un niveau clé avec volume, puis inverse la tendance. Il cible les entrées sur le retest de ce niveau après la réversal. La philosophie d'entrée repose sur la validation du niveau comme support/résistance, avec un risque-récompense (RR) ciblé et une confirmation de volume/alignement sur les TF supérieures.

## Aspects techniques
- Symboles supportés : non spécifié
- Timeframes requises : toutes (TF des candles)
- Inputs : sentinel_results (contexte du breaker), bias (HTF), last_price
- Conditions d'entrée : prix proche du break_level (max_retest_proximity_pct), SL calculé avec ATR, RR >= min_rr
- Calcul SL/TP : Bullish: SL = zone_low - sl_buffer_atr_factor*ATR, TP = entry + RR*(entry-SL) ; Bearish: SL = zone_high + sl_buffer_atr_factor*ATR, TP = entry - RR*(SL-entry)
- Paramètres : min_confidence, min_rr, target_rr, sl_buffer_atr_factor, entry_buffer_pct, max_retest_proximity_pct
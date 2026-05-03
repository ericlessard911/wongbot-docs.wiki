# Range Breakout

## Fonctionnalité

Ce playbook détecte les ruptures de zones de consolidation (range breakout) en analysant les signaux de déplacement (displacement) et les indicateurs de volatilité. Il cible les scénarios où le prix franchit les limites d'une zone de trading établie, en priorisant les mouvements à forte expansion de volume. La philosophie d'entrée repose sur la validation de la rupture par un signal de déplacement clair, avec un respect strict des seuils de risque et de récompense (RR).

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes requises : toutes (via paramètre 'timeframe')
- Inputs : sentinel_results (résultats des sentinels), bias (orientation haussière/baisse)
- Conditions d'entrée : 
  - Signal de déplacement clair en dehors de la zone de consolidation
  - Expansion du volume supérieur à 'vol_expansion_threshold'
  - Respect des seuils de distance par rapport aux bords de la zone
- Calcul SL/TP : non spécifié
- Paramètres :
  - min_range_bars (20)
  - vol_expansion_threshold (1.5)
  - max_entry_dist_mult (0.5)
  - tp_mode ('institutional')
  - min_rr (2.0)
  - min_risk_atr_mult (0.5)
  - base_conf_floor (0.15)
  - htf_align_bonus (0.12)
  - anti_chase_bonus (0.05)
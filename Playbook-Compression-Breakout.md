# Compression Breakout

## Fonctionnalité

Ce playbook détecte les scénarios de breakout sur des zones de compression (range compression). Il cible les situations où le prix brise un canal étroit après une phase de consolidation, en priorisant les fakeouts et les retests. La philosophie d'entrée repose sur l'asymétrie risque-récompense (RR) calculée via l'ATR et le mouvement attendu, avec des seuils minimaux de RR (2.0x).

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes : non spécifié
- Inputs : sentinel_results (contenant le contexte de compression), bias (HTF), comp (contexte de compression)
- Conditions d'entrée : 
  - Fakeout détecté (prix en dehors du canal de compression)
  - Breakout du canal haute/basse
  - Retest dans la zone de résistance/soutien (±1 ATR du canal)
- Calcul SL/TP : 
  - SL = borne du canal ± (ATR × multiplicateur)
  - TP = entrée + mouvement attendu
  - RR = (TP - entrée) / (entrée - SL)
- Paramètres : 
  - atr_chop_threshold_k
  - atr_sl_fakeout_k
  - atr_sl_breakout_k
  - atr_sl_retest_k
  - min_rr
  - expected_move_scale
  - max_hold_bars_* (fakeout, breakout, retest)
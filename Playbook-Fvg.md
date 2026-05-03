# Fvg

## Fonctionnalite

Ce playbook traite les signaux FVG (Fibonacci Vertical Gap) détectés par le sentinel fvg_v3. Il cible les scénarios de retracement moyen vers le centre du gap, en particulier les cas où le prix est en dehors de la zone FVG. La philosophie d'entrée repose sur l'attente d'un rebond au milieu du gap, avec un SL calculé au-delà de l'extrémité opposée et un TP basé sur un multiple de risque.

## Aspects techniques

- **Symboles supportés** : non spécifié
- **Timeframes supportés** : 5m, 15m, 30m, 1h, 2h, 4h
- **Inputs** : sentinel_results, bias, context (contenant les données FVG)
- **Conditions d'entrée** : 
  - Données FVG valides avec confiance >= 0.60
  - Taille du FVG >= 0.30 * ATR
  - Prix actuel dans la zone FVG (ou autorisé à être en dehors)
  - R ratio >= 1.50 après calcul SL/TP
- **Calcul SL/TP** : 
  - SL = extrémité opposée + 0.20 * ATR
  - TP = entry + 2.0 * risque (ou 3x selon structure_atr_mult)
- **Paramètres** : allowed_timeframes, min_confidence, min_fvg_size_atr_mult, sl_buffer_atr_mult, tp_r_multiple, rr_min, price_decimals
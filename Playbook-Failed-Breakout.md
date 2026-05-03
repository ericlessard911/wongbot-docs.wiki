# Failed Breakout

## Fonctionnalité

Ce playbook détecte les *failed breakouts* (faux-breakouts) sur des structures de prix clés. Il cible les scénarios où le prix brise une zone de résistance/support mais échoue à maintenir cette rupture, puis revient dans la zone. L'entrée est prise dans la direction opposée à la rupture échouée, en profitant de la réaction de rejet/absorption du marché.

Philosophie d'entrée : *Fade the failed breakout* (faire face au faux-breakout). Le système attend une confirmation de volume et de structure (re-entry) avant d'ouvrir une position, évitant les fausses ruptures.

## Aspects techniques

- **Symboles supportés** : non spécifié (dépend des données passées au playbook)
- **Timeframes** : 5m, 15m, 30m, 1h
- **Inputs** : sentinel_results (résultats des signaux), bias (HTF), candles (données OHLCV)
- **Conditions d'entrée** : 
  - Détection d'une rupture de zone échouée (re-entry dans la zone)
  - Volume de rupture > avg_volume * breakout_volume_ratio
  - Volume de rejet > volume de rupture * reversal_volume_ratio
  - Re-entry minimum de ATR * min_reentry_atr_factor
- **Calcul SL/TP** : 
  - SL = bordure de zone + (ATR * sl_atr_multiplier)
  - TP = premier niveau structuré (zone/moyenne) ou ATR * tp_atr_multiplier
- **Paramètres** : 
  - min_confidence (0.55)
  - min_rr (1.8)
  - breakout_volume_ratio (1.05)
  - reversal_volume_ratio (0.75)
  - min_reentry_atr_factor (0.05)
  - require_latest_failure (True)
  - atr_period (14)
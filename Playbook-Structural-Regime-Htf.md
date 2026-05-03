# Structural Regime Htf

## Fonctionnalite

Ce playbook détecte les régimes structurels sur les horizons temporels longs (HTF) alignés avec le bias du marché. Il cible les scénarios de tendance établie où le cadre structurel (sentinels) confirme une direction claire (long/short). La philosophie d'entrée repose sur le surf de la vague : entrer sur un retest de zone clé (OB/FVG) plutôt que de chasser un breakout, avec un SL structurel basé sur le swing opposé ou ATR.

## Aspects techniques

- Symboles supportés : FOREX, METALS, CRYPTO
- Timeframes requises : 1h, 4h
- Inputs : sentinel_results (structure), bias (direction), vol_regime, market_regime
- Conditions d'entrée : 
  - Direction structurelle == direction du bias
  - Confiance structurelle ≥ 0.7
  - Au moins 2 sentinels qualificatives
  - Pas de régime de volatilité extrême/range serré
- Calcul SL/TP : 
  - SL = swing opposé ± buffer (0.2%) ou ATR*1.5
  - TP = entrée + (SL distance * 2.0)
- Paramètres : 
  - sr_conf_floor=0.7
  - cooldown_cycles=3
  - target_rr=2.0
  - min_rr=2.0/max_rr=4.0
  - sl_buffer_pct=0.002
  - atr_sl_multiplier=1.5
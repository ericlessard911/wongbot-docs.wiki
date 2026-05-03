# Ifvg Trend Continuation

## Fonctionnalité

Ce playbook détecte les setups de continuation de tendance alignés sur le bias dominant (trend-aligned) via des signaux IFVG. Il cible les scénarios où le prix reteste une zone de résistance/soutien inversée en direction du bias principal. La philosophie d'entrée repose sur "surf the wave" : entrer dans le sens de la tendance, avec une asymétrie protégée (SL au niveau de l'autre côté de la zone IFVG) et un RR ciblé à 2.0x.

## Aspects techniques

- Symboles supportés : FOREX, METALS, CRYPTO
- Timeframes supportés : 5m, 15m, 30m, 1h
- Inputs : sentinel_results (résultats des sentinels IFVG), bias (direction et force du bias HTF)
- Conditions d'entrée : 
  - IFVG.direction == bias.direction (alignement de tendance)
  - Confiance IFVG >= 0.65
  - Confirmation structurelle (MSS/BOS alignés ou prix dans la zone IFVG)
  - Retest de la zone IFVG inverse (prix proche de la zone)
- Calcul SL/TP : 
  - SL = extrême de retest (ou bord de zone) * (1 ± buffer)
  - TP = entry + (SL_distance * 2.0) (RR 2.0x)
- Paramètres : 
  - ifvg_conf_floor_static (0.65)
  - cooldown_cycles (3)
  - target_rr (2.0)
  - min_rr/max_rr (1.5-2.5)
  - position_size_factor (1.0)
  - sl_buffer_pct (0.002)
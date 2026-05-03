# Counter Trend Ifvg

## Fonctionnalité

Ce playbook détecte des structures de contre-tendance basées sur des IFVG (Inside Bar with False Breakout) avec une philosophie strictement contrôlée. Il cible les scénarios où une réversal technique est confirmé par la micro-structure (MSS/BOS) et la liquidité, sans combattre une tendance forte. L'entrée se fait uniquement lorsque le IFVG est en opposition au bias principal, avec un seuil de confiance dynamique ajusté en fonction de la force du bias.

## Aspects techniques

- Symboles supportés : FOREX, METALS, CRYPTO
- Timeframes supportés : SETUP (5m, 15m, 30m), EXECUTION (15m, 30m, 1h)
- Inputs : sentinel_results (IFVG data), bias (direction et force), sweepflow, microstructure, liquidity context
- Conditions d'entrée : IFVG.dir opposé au bias, confiance >= seuil dynamique (max(0.65, bias_strength*0.85)), sweepflow aligné, microstructure confirmée, liquidité présente
- Calcul SL/TP : SL basé sur la zone de résistance/support avec buffer (0.2%), TP à 0.5x SL (RR 0.5), avec bandes de RR [0.3, 0.6]
- Paramètres : position_size_factor=0.33, target_rr=0.5, min_rr=0.3, max_rr=0.6, sl_buffer_pct=0.002, ifvg_conf_floor_static=0.65, ifvg_conf_floor_dyn_factor=0.85, max_bias_strength_for_trade=0.85, sweepflow_max_confidence=0.35
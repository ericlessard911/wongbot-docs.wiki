# Cost Drag Integration Guide

## Fonctionnalité

Ce module intègre le calcul du cost drag dans le pipeline décisionnel, ajustant la confiance et la taille des positions en fonction des coûts associés aux trades. Il est invoqué à trois niveaux : filtrage des décisions, ajustement de la taille de position, et insertion dans la base de données. Il gère également une vérification finale avant l'exécution des trades.

## Aspects techniques

- **Type de module** : Orchestrator/Resolver
- **Inputs** : prix d'entrée, take profit, stop loss, coûts totaux, confiance brute, symbol
- **Outputs** : confidence_after_cost, reason_code, cost_drag, tp_distance_pips, sl_distance_pips
- **Logique principale** : 
  - Calcule le cost drag en comparant les distances TP/SL aux coûts
  - Ajuste la confiance brute en fonction du cost drag
  - Déclenche un rejet si le cost drag est léthal
  - Ajuste la taille de position selon le cost drag
- **Dépendances internes** : get_pip_value, clamp, build_cost_snapshot
- **Paramètres de tuning** : 
  - `cost_total_pips` (dans context['cost_total_pips'])
  - `pip_value` (dans get_pip_value)
  - `EPSILON` (clamped à 0.01 pips)
  - `clamping_bounds` (0.0 et 1.0 pour la confiance)

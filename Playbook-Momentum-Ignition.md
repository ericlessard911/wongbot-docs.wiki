# Momentum Ignition

## Fonctionnalité

Le playbook détecte un pullback structuré après un candle de déplacement confirmé. Il cible des scénarios de continuation de tendance où le marché reprend le mouvement initial. La philosophie d'entrée repose sur un pullback contrôlé avec un signal de continuation fort, évitant les entrées sur le déplacement lui-même.

## Aspects techniques

- **Symboles supportés** : crypto (spécifié dans `market_type_required`)
- **Timeframes** : 5m, 15m (dans `allowed_timeframes`)
- **Inputs** : `sentinel_results`, `htf_bias`, `candles`, `current_price`
- **Conditions d'entrée** : déplacement confirmé (score ≥ 0.45), pullback contrôlé (≤ 75% du body), volume du pullback ≤ 90% du déplacement, signal de continuation (hold candle), et alignement de direction avec les sentinels (marketflow, cyclemaster)
- **Calcul SL/TP** : SL = ATR × 0.25 (max 1.75×ATR), TP = ATR × 3.0 + extension du body × 0.5 (mode conservatif par défaut)
- **Paramètres** : `min_displacement_score`, `min_confidence`, `min_rr`, `target_rr`, `disp_body_factor`, `disp_volume_ratio_min`, `max_pullback_pct`, `pullback_min_pct`, `optimal_pullback_low`, `optimal_pullback_high`, `sl_atr_multiplier`, `tp_atr_multiplier`, `entry_mode`, `max_signal_age_bars`
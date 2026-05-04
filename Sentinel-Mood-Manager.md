# Mood Manager

## Fonctionnalite

Le Mood Manager détecte l'état de fatigue et de cooldown des signaux de sentinels, ainsi que l'état global du marché (health, stress, cognitive conflict). Il calcule des pénalités multiplicatives sur la confiance des signaux plutôt que de bloquer les trades (veto). Ce sentinel est utilisé pour:

- Suivre la fatigue par sentinels (ex: BOS, BPR, IFVG)
- Calculer des scores de santé pour chaque sentinels
- Fournir un multiplicateur de risque global pour le sizing des positions
- Classer le marché en états (HEALTHY, NOISY, FATIGUED, EXHAUSTED)

Les conditions pour bullish/bearish/neutral:

- Bullish: health > 0.75 et std_dev_health < 0.25 (marché sain)
- Bearish: health < 0.30 et std_dev_health > 0.25 (marché fatigué)
- Neutral: 0.30 ≤ health ≤ 0.75 ou std_dev_health > 0.25 (marché bruité)

## Aspects techniques

- Type de sentinel: Structurel (tracking de fatigue) + Contextuel (market_state)
- Inputs:
  - Candles
  - Levels DB
  - HTF bias
  - Autres sentinels
- Outputs:
  - health (0-1)
  - fatigue_penalty
  - cooldown_penalty
  - market_state (HEALTHY/NOISY/FATIGUED/EXHAUSTED)
  - risk_multiplier
- Logique principale:
  1. Calcul de fatigue via avg_confidence * confidence_weight
  2. Cooldown via timestamp de dernier signal
  3. Stress multiplier pour ajuster les seuils
  4. Variance des health pour détecter cognitive conflict
- Dependances internes:
  - bot_trading.sentinels_tracking
  - bot_trading.sentinel_mood_history
  - market_filter
- Parametres de tuning:
  - max_signals_per_window
  - confidence_threshold
  - stress_fatigue_multiplier
  - window_size_bars
- Timeframes supportes: 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w, 1M

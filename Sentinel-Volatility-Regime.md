# Volatility Regime

## Fonctionnalite

Ce sentinel observe les transitions de regime de volatilité (LOW/NORMAL/HIGH) et rapporte des faits sans voter directionnellement. Il detecte les changements de regime via l'analyse historique et courante de volatilité, en utilisant le VolatilityManager. Les conditions declencheurs sont:

- Transition de regime (LOW->NORMAL, NORMAL->HIGH, etc.) avec sensibilite definie par transition_sensitivity
- Regime stable (aucune transition) avec confiance calculee selon le regime actuel
- Erreur de seeding historique (donnees insuffisantes ou stale)

Les signaux sont toujours neutraux, car ce sentinel est un observateur pas un decideur. Il fournit des metriques pour les playbooks via payload["metrics"].

## Aspects techniques

- Type: regime
- Inputs: candles, levels DB, htf_bias, autres sentinels
- Outputs: direction=neutral, confidence (0-1), meta keys (history_valid, staleness)
- Logique principale:
  1. Seeding historique avec VolatilityManager
  2. Detection de transition ou regime stable
  3. Calcul de confiance selon regime et duree
  4. Enrichissement T3 avec phase canonique
- Dependances: VolatilityManager, market_filter, SentinelWeightingAdapter (optionnel)
- Parametres de tuning:
  - lookback_bars (20)
  - confirmation_bars (3)
  - transition_sensitivity (0.10)
  - seed_max_iters (12)
  - seed_stride (3)
  - verbosity (NORMAL)
- Timeframes supportes: tous (filter explicite dans le code)

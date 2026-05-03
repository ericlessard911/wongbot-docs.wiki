# Multi Timeframe Gates

## Fonctionnalite
Le module `multi_timeframe_gates.py` implémente une validation hiérarchique des signaux de trading à travers trois horizons temporels : 4H (macro), 1H (mésos) et 5M (micro). Il assure une validation progressive avec un mécanisme de fail-fast : si un niveau de validation échoue, le processus s'arrête. Le module passe un contexte entre les étapes (4H → 1H → 5M) pour aligner les décisions de trading avec des seuils de confiance, des zones d'entrée et des ratios de risque/récompense.

## Aspects techniques
- **Type** : Orchestrator
- **Inputs** : sentiment_4h, sentiment_1h, sentiment_5m, entry_price_5m, context_4h, context_1h
- **Outputs** : GateContext (avec passed, score, confidence, direction, zone d'entrée, SL/TP)
- **Logique principale** : 
  1. Validation 4H (score ≥ 60, conf ≥ 0.70, direction claire)
  2. Validation 1H (alignement avec 4H, zone d'entrée définie, SL/TP)
  3. Validation 5M (entrée dans zone 1H, RR ≥ 2.0)
  4. Cascade fail-fast si un niveau échoue
- **Dépendances** : utils.logger, utils.timeframe_normalizer, dataclasses
- **Paramètres de tuning** : 
  - `THRESHOLDS` (min_score, min_conf par timeframe)
  - `MIN_RR_RATIO` (ratio risque/récompense minimal)

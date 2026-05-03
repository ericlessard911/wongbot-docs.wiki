# Broker Validation Multi Gate

## Fonctionnalite
Le module `broker_validation_multi_gate.py` est un moteur de validation multi-broker (Institutional v2) qui valide et alloue des brokers en fonction de critères tels que la volatilité, le ratio de risque, et les conditions du marché. Il interagit avec la base de données pour récupérer des données de santé et de coûts des brokers, applique des multiplicateurs basés sur ces données, et retourne des résultats de validation structurés. Ce module est invoqué lors de la prise de décision de trading pour déterminer quels brokers sont autorisés et comment allouer les trades.

## Aspects techniques
- **Type de module** : Engine
- **Inputs** : Paramètres de trade (symbol, timeframe, direction, entry, sl, tp, risk_pct, rr_ratio, confidence, atr, avg_range, trend_strength)
- **Outputs** : success, approved_brokers, broker_validations, allocation, trades_to_create, decision_hash, reason_code, meta
- **Logique principale** : 
  1. Extraction et validation des données de décision
  2. Calcul du contexte de volatilité et détection du régime de marché
  3. Vérification des seuils de risque et de budget de perte quotidienne
  4. Validation des brokers via des multiplicateurs de santé et de coût
  5. Allocation des trades et construction des ordres
- **Dependances internes** : sqlalchemy, utils.logger, helpers (_compute_rr, _norm_direction, _json_stable, _tf_seconds)
- **Parametres de tuning** : 
  - `min_rr` (1.50)
  - `base_min_score` (0.52)
  - `max_brokers` (2)
  - `max_alloc` (0.80)
  - `vol_extreme_penalty_mult` (0.90)
  - `slippage_penalty_base` (1.00)
  - `risk_pct_max_under_extreme_vol` (1.25)
  - `toxic_micro_tf5m_cost_floor` (0.85)
  - `toxic_micro_tf15m_cost_floor` (0.70)
  - `vol_extreme_min_rr` (2.0)
  - `vol_high_min_rr_crypto` (1.6)
  - `vol_high_min_rr_default` (1.8)
  - `daily_max_losses` (3)
  - `daily_max_drawdown_pct` (-1.0)
  - `fee_table_map` (bitget, kraken, tradelocker, coinbase)
  - `allowed_fee_tables` (set des tables de frais autorisées)

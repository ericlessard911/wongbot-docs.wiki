# Cross Broker Adjuster

## Fonctionnalite
Le module Cross Broker Adjuster corrige les écarts de prix entre le broker d'analyse (Bitget) et le broker d'exécution (MT5, TradeLocker). Il ajuste les niveaux d'entrée, SL et TP pour maintenir le ratio risque-récompense (RR) acceptable. Appelé lors des exécutions cross-broker pour éviter les écarts de prix qui perturberaient la stratégie.

## Aspects techniques
- Type : Orchestrator
- Inputs : symbol, execution_broker, analysis_price, execution_price, original_entry, original_sl, original_tp, market_type
- Outputs : BrokerAdjustment (approved, adjusted levels, RR, reasons)
- Logique principale : 1. Calcule delta prix 2. Détermine type d'ajustement (none/minor/major) 3. Ajuste levels selon direction (LONG/SHORT) 4. Vérifie RR après ajustement
- Dependances : DRIFT_THRESHOLDS, SYMBOL_OVERRIDES, FRICTION_COSTS
- Paramètres : DRIFT_THRESHOLDS (minor/major thresholds), FRICTION_COSTS (broker-specific friction)
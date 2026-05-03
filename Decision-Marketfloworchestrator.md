# Marketfloworchestrator

## Fonctionnalite
Le MarketFlowOrchestrator est le module de décision final qui fusionne les dynamiques de tendance (CycleFlow), de liquidité (LiquidityFlow) et de structure (BOS/MSS). Il produit un score de 0 à 1, une direction (bullish/bearish), une phase (expansion/capitulation), et 50+ tags contextuels. Ce module est invoqué par le pipeline de décision après les sentinels pour produire le signal final avant exécution.

## Aspects techniques
- Type : Orchestrator
- Inputs : symbol, timeframe, cache, params
- Outputs : direction, score, phase, tags, guardian_state
- Logique principale : 1. Exécute CycleFlow/LiquidityFlow 2. Analyse la convergence 3. Aligne la structure 4. Fusionne les scores 5. Applique les pénalités de guardian 6. Génère les tags contextuels
- Dependances internes : CycleFlowEngineV3, LiquidityFlowEngineV3, MarketContextMediator
- Paramètres de tuning : cycle_weight, liquidity_weight, structure_weight, convergence_weight, direction_bullish_threshold, direction_bearish_threshold
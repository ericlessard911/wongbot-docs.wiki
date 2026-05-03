# Liquidityfloworchestrator

## Fonctionnalite
Le module LiquidityFlowOrchestrator est un moteur de prise de décision central dans WongBot, intégrant des signaux de liquidité (sweeps, order blocks, FVGs, imbalances) pour calculer une note et déterminer la direction (bullish/bearish/neutral). Il fournit des tags contextuels et gère les risques via un overlay de gardien. Appelé par le PlaybookEngine pour générer des décisions de trading.

## Aspects techniques
- Type : Orchestrator
- Inputs : données OHLCV, paramètres, cache
- Outputs : direction, score, tags, metadata, liquidity_bias
- Logique principale : 
  1. Fetch candles avec cache TTL
  2. Détecte sweeps, order blocks, FVGs, imbalances
  3. Fusion des signaux via un kernel de score
  4. Applique l'overlay de gardien (stress, lucidité)
  5. Génère des tags cognitifs et une direction finale
- Dependances : BaseModule, utils.logger, sqlalchemy
- Parametres de tuning : 
  - ob_strength_weight, fvg_strength_weight
  - sweep_weight, trap_penalty
  - guardian_stress_penalty, guardian_trust_floor
  - w_1h, w_4h, w_1d
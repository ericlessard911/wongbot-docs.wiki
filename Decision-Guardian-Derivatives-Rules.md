# Guardian Derivatives Rules

## Fonctionnalite
Module de gating pour trades derivatifs basé sur 5 règles de Wong (v2.0). Analyse le contexte des dérivés (funding rate, OI, liquidités) pour décider d'APPROUVER, HOLD ou REJETER. Invoqué via evaluate_derivatives_gate_v2() lors de l'évaluation des signaux.

## Aspects techniques
- Type: Gate
- Inputs: signal_bias (BULLISH/BEARISH), derivatives (DerivativesContextV2)
- Outputs: DerivativesGateDecisionV2 (verdict + modifiers)
- Logique principale: Applique 5 règles prioritaires pour détecter des situations risquées (crowded trade, squeeze, post-panic)
- Dependances: DerivativesContextV2, logging
- Parametres: boost_confidence (-0.30/+0.30), size_multiplier (0.5-1.0), hold_candles (0-3)

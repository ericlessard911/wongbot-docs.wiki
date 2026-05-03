# Cognitive Synthesizer

## Fonctionnalite
Orchestrator module merging outputs from cyclemaster, momentum_flow, order_flow, structure_flow decision modules. Aggregates directional votes weighted by module-specific confidence scores to produce unified trading recommendation. Called by playbooks to synthesize multi-module decision outputs.

## Aspects techniques
- Type: orchestrator
- Inputs: Dictionary of module outputs {module_name: {confidence, direction, signals}}
- Outputs: {status, final_confidence, recommendation, reason, module_breakdown, direction_votes}
- Logique principale:
  - Weighted confidence scoring
  - Directional vote counting
  - Dynamic weight updates
  - Database synthesis result storage
- Dependances internes: sqlalchemy, json, datetime, logging
- Parametres de tuning: self.weights (cyclemaster:0.35, momentum_flow:0.25, order_flow:0.20, structure_flow:0.20)
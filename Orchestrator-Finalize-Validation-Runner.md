# Finalize — Validation Runner

## Fonctionnalite
Le module execute la validation finale des decisions en integrant les controles de cost drag. Il verifie les criteres de validite des trades via DecisionValidator, injecte les resultats de cost drag dans les checks, et applique des regles de veto critique. Appelle par les playbooks lors de la validation des decisons avant execution.

## Aspects techniques
- Type: Orchestrator
- Inputs: engine, core_packet (dict avec symbol, timeframe, etc.), verbosity
- Outputs: validation objet avec checks (dict de resultats) et ok (bool)
- Logique principale:
  1. Exe DecisionValidator.validate_all()
  2. Injecte cost_drag checks avec normalisation
  3. Met a jour validation.ok et reasons en cas de veto
  4. Log details selon verbosity
- Dependances: DecisionValidator, validate_cost_drag_from_packet
- Parametres de tuning:
  - VERBOSITY_LEVEL (via verbosity arg)
  - _DEFAULT_PARAMS dans orchestrator.decision_validator
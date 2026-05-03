# Finalize — Gate Runner

## Fonctionnalite
Le module exécute le gate de décision (validation + core_packet) et normalise les résultats (status, reason_code, checks). Il est invoqué en fin de pipeline pour valider les décisions avant exécution.

## Aspects techniques
- Type : orchestrator
- Inputs : validation (objet), core_packet (dict)
- Outputs : GateResult avec status normalisé (accepted/rejected/hold), reason_code canonique, checks
- Logique principale : 1. Appliquer le gate 2. Normaliser status 3. Gérer erreurs avec fallback
- Dependances : orchestrator.decision_gate.apply_gate, utils.logger
- Parametres de tuning : non specifie
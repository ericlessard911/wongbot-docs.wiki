# Guardian Integration Example

## Fonctionnalite
Le module `GuardianControllerWithPlaybookGate` integre le PlaybookGate dans la pipeline d'evaluation des decisions. Il verifie les playbooks, les seuils de stress/lucidite/confiance, et le ratio risque/rendement avant d'approuver un trade. C'est un controleur de decision avec integration de gate de playbook.

## Aspects techniques
- Type de module : Controller / Orchestrator
- Inputs : strategy_name, decision, playbook_results, symbol, timeframe, stress_level, lucidity, trust_level
- Outputs : Dict avec status (APPROVED/REJECTED/HOLD), reason_code, details complet
- Logique principale :
  1. Evaluation PlaybookGate (rejet immediat si veto)
  2. Verifications de stress/lucidite/confiance
  3. Calcul ratio risque/rendement
  4. Decision finale avec audit trail
- Dependances internes : PlaybookGate, helpers _evaluate_*
- Parametres de tuning :
  - stress_threshold (0.75)
  - lucidity_threshold (0.60)
  - trust_threshold (0.65)
  - min_rr (2.0)
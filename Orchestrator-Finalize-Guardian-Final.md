# Finalize — Guardian Final

## Fonctionnalite
Module de gate final qui valide les seuils de confiance avant d'approuver un trade. Il lit la confiance effective post-cost-drag et retourne TAKE/HOLD/REJECT avec code raison. Invoqué en fin de pipeline après validation des signaux et confluence.

## Aspects techniques
- Type : orchestrator
- Inputs : core_packet (contenant confiance brute et post-cost-drag)
- Outputs : {status, final_verdict, reason_code, conf_raw, conf_after_cost}
- Logique principale :
  1. Vérifie conf_after_cost < NO_EDGE_FLOOR (0.20) → REJECT
  2. Vérifie conf_raw < 0.25 → REJECT
  3. Vérifie conf_raw < 0.32 → HOLD
  4. Sinon → TAKE
- Dependances : utils.logger, cost_drag.py
- Paramètres de tuning :
  - NO_EDGE_FLOOR = 0.20
  - seuils de confiance brute (0.25, 0.32)
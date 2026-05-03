# Guardian Integration Snippet

## Fonctionnalite
Ce module integre le PlaybookGate dans le GuardianController pour enforcer les regles des playbook avant les checks de risque. Il traite les statuts de gate (REJECTED/HOLD/APPROVED), applique des checks de risque (stress, lucidite, trust) et calcule le R/R. Les resultats incluent un audit trail complet pour le logging.

## Aspects techniques
- Type de module: Gate
- Inputs: strategy_name, decision, playbook_results, symbol, timeframe, stress_level, lucidity, trust_level
- Outputs: dict avec status (APPROVED/REJECTED/HOLD), details de gate, R/R, flags multi-strategie
- Logique principale:
  1. Vérification PlaybookGate (REJECTED → retour immédiat)
  2. Gestion HOLD (attente de confirmation)
  3. Checks de risque (stress, lucidité, trust)
  4. Calcul R/R et vérification min_rr
- Dependances internes: PlaybookGate, decision
- Parametres de tuning:
  - stress_threshold
  - lucidity_threshold
  - trust_threshold
  - min_rr
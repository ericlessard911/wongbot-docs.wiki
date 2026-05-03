# Decision Gate

## Fonctionnalite
Le module `decision_gate.py` est le point d'entrée unique pour les décisions YES/NO dans le système de trading. Il gère trois phases : 
- **pre_gate** : Vérifications strictes avant toute validation (politique, blocages, conformité)
- **apply_gate** : Logique de validation centrale basée sur les résultats de validation
- **post_gate** : Audit post-décision (signature, métriques, logs)

Il assure la conformité aux politiques, gère les risques (exposition, maintenance broker), et bloque les entrées conflictuelles (positions ouvertes). Appelé par l'orchestrator_core avant toute exécution de trade.

## Aspects techniques
- **Type** : Gate (module de validation)
- **Inputs** : 
  - `core_packet` (dictionnaire contenant symbol, timeframe, direction, etc.)
  - `validation` (résultat de validation)
- **Outputs** : 
  - `GateResult` avec status (accepted/rejected), reason_code, checks, et message
- **Logique principale** : 
  1. **pre_gate** : Vérifie les politiques de timeframe, Guardian, exposition, maintenance broker, et positions ouvertes
  2. **apply_gate** : Applique la validation finale, inclut la vérification de l'alignement de direction (sentinels vs playbook)
  3. **post_gate** : Audits de signature, métriques, et logs de conformité
- **Dépendances internes** : 
  - `policy.timeframe_policy`
  - `decision.guardian_controller`
  - `risk.exposure_manager`
  - `utils.broker_maintenance_checker`
  - `utils.Bitget_ArmyKnife`
- **Paramètres de tuning** : 
  - `TIMEFRAME_DISABLED` (politique de timeframe)
  - `GUARDIAN_DENY` (blocage dur du Guardian)
  - `RISK_EXPOSURE_MAX` (limite d'exposition)
  - `BROKER_MAINTENANCE` (maintenance broker)
  - `SYMBOL_ALREADY_IN_POSITION` (position ouverte existante)


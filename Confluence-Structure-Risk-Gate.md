# Structure Risk Gate

## Fonctionnalite

Le module Structure Risk Gate intègre les résolveurs de conflits de structure (BOS vs CHoCH) et de risque (Exhaustion/Sweep/Distribution) en un seul "gate". Il évalue les conflits entre signaux de structure et de risque pour produire une directive unique (REJECT, HOLD, PENALTY, NO_ACTION). Ce module est invoqué par confluence_engine (en tant que gate principal), playbook_engine (pour filtrer les décisions) et en mode standalone (pour validation externe). Il fournit un seuil de risque basé sur des seuils de confiance et des pondérations temporelles (HTF/MTF/LTF).

## Aspects techniques

- Type de module : Resolver
- Inputs : signal_results (dict), context dict, batch de sentinels, timeframe
- Outputs : dict avec "action", "dominant_risk", "penalty", "reason_code", "notes" et "evidence"
- Logique principale : 
  1. Résout les conflits de structure via resolve_structure_conflicts
  2. Résout les risques via resolve_bos_vs_risks
  3. Fusionne les rapports via merge_reports en priorisant la gravité (severity)
  4. Applique les seuils de risque (hard_threshold=0.65, hold_threshold=0.55, penalty_threshold=0.40)
- Dependances internes : 
  - confluence.conflict_resolvers.structure_conflict_resolver
  - confluence.conflict_resolvers.risk_conflict_resolver
  - confluence.conflict_resolvers.conflict_merge
- Parametres de tuning : 
  - hard_threshold (0.65)
  - hold_threshold (0.55)
  - penalty_threshold (0.40)
  - htf_weight (0.50)
  - mtf_weight (0.30)
  - ltf_weight (0.20)
  - multi_risk_escalation (True)
  - require_direction_for_sweep (True)
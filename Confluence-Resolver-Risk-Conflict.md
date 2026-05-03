# Resolver — Risk Conflict

## Fonctionnalite

Ce module detecte les conflits entre les signaux BOS (continuation) et les indicateurs de risque (exhaustion, sweep, distribution). Il joue un role critique dans la chaine confluence en filtrant les signaux contradictoires et en generant des rapports de conflit avec des actions (rejet, attente, penalisation). Invocable par confluence_engine, playbook_engine ou en standalone pour valider les decisions de trade.

## Aspects techniques

- Type de module: resolver
- Inputs: signal_results, context dict, batch de sentinels
- Outputs: score, dict, decision augmentee avec penalties
- Logique principale:
  1. Classification des signaux par type (BOS/risk)
  2. Evaluation des seuils de risque via RiskConflictConfig
  3. Calcul de dominance margin pour decision graduee
  4. Generation de rapport avec action (REJECT/HOLD/ALLOW)
- Dependances internes: confluence.risk_conflict_loader, utils.db_engine
- Parametres de tuning:
  - cfg.hold_threshold_distribution
  - cfg.penalty_distribution
  - cfg.dominance_delta_allow
  - cfg.require_direction_for_sweep
  - cfg.missing_direction_default_action